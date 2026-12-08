# Blog App

A Flutter blogging app backed by Supabase, built with Clean Architecture and the BLoC pattern. Users can sign up/log in, browse blogs, view a blog in detail, and upload new blogs with an image.

## Tech Stack

- **Flutter / Dart**
- **Supabase** — auth, Postgres database, storage buckets
- **flutter_bloc** — state management (Bloc + Cubit)
- **get_it** — service locator / dependency injection
- **fpdart** — functional error handling (`Either<Failure, T>`)
- **uuid**, **intl**, **image_picker**

## Architecture

Each feature (`auth`, `blog`) follows the same three-layer Clean Architecture split:

```
lib/features/<feature>/
├── domain/            # Pure Dart — no Flutter, no Supabase
│   ├── entites/       # Business objects (Blog, User)
│   ├── repository/    # Abstract contracts (interfaces only)
│   └── useCases/       # One class per action, calls the repository
├── data/               # Implements the domain contracts
│   ├── model/          # DTOs — extend the entity, add fromJson/toJson
│   ├── datasources/    # Talks to Supabase directly
│   └── repository/     # Implements the domain repository interface
└── presentation/       # Flutter UI
    ├── bloc/           # Bloc/Cubit + Events + States
    ├── pages/          # Screens
    └── widgets/        # Reusable UI pieces
```

**Dependency rule:** `presentation` → `domain` ← `data`. The domain layer never imports Flutter or Supabase — usecases depend only on the abstract repository interface, so the data layer (and Supabase itself) could be swapped out without touching business logic.

**Error handling:** the data layer throws `ServerException`. The repository implementation is the only place that catches it and converts it into `Left(Failure(message))`. Everything above the repository (usecases, blocs, UI) only ever deals with `Either<Failure, T>` — never a raw exception.

## State Management: Bloc, Cubit & Provider

| Concept | What it is | Used for |
|---|---|---|
| **Cubit** | Minimal state container — call a method, it `emit()`s a new state directly. No events. | `AppUserCubit` — one method (`updateUser`), simple global flag |
| **Bloc** | Same idea, but state changes are triggered by typed **events** routed through `on<EventType>(handler)`. Better when several distinct triggers share common behavior. | `AuthBloc`, `BlogBloc` — multiple triggers (signup/login/session-check, upload/fetch) that all share a loading state |
| **BlocProvider / MultiBlocProvider** | Exposes an already-built Bloc/Cubit instance to the widget tree (via `InheritedWidget`) so any descendant can `context.read<T>()` or rebuild on state changes with `BlocBuilder`/`BlocConsumer`/`BlocSelector`. | Registered once at the app root in `main.dart` |

```dart
// main.dart
runApp(MultiBlocProvider(
  providers: [
    BlocProvider(create: (_) => serviceLocator<AppUserCubit>()),
    BlocProvider(create: (_) => serviceLocator<AuthBloc>()),
    BlocProvider(create: (_) => serviceLocator<BlogBloc>()),
  ],
  child: const MyApp(),
));
```

`get_it` (`serviceLocator`) **builds** the objects and wires their constructor dependencies; `BlocProvider` **exposes** those already-built objects to the widget tree. Two different jobs, two different tools.

### Why `AppUserCubit` is separate from `AuthBloc`

`AuthBloc` answers *"is this login/signup attempt succeeding right now"* — a one-shot flow with its own loading/failure states. `AppUserCubit` answers *"is someone logged in, globally, right now"* — state the whole app needs (e.g. to decide the home screen). `AuthBloc` depends on `AppUserCubit` via constructor injection and calls `appUserCubit.updateUser(user)` whenever login/signup/session-check succeeds, so the root widget only has to watch `AppUserCubit`, not `AuthBloc`'s internal flow states.

```dart
// AppUserCubit — core/common/cubits/app_user/app_user_cubit.dart
class AppUserCubit extends Cubit<AppUserState> {
  AppUserCubit() : super(AppUserInitial());
  void updateUser(User? user) {
    emit(user == null ? AppUserInitial() : AppUserLoggedIn(user));
  }
}
```

The app root reacts to it directly:

```dart
// main.dart
home: BlocSelector<AppUserCubit, AppUserState, bool>(
  selector: (state) => state is AppUserLoggedIn,
  builder: (context, isLoggedIn) => isLoggedIn ? const BlogPage() : LoginPage(),
),
```

## Module: Auth

| Layer | File | Role |
|---|---|---|
| Contract | `lib/repository/auth_repository.dart` | Declares `signUpWithEmailPassword`, `loginWithEmailPassword`, `CurrentUser()` — all return `Either<Failure, User>` |
| Impl | `features/auth/data/repositories/auth_repository_imp.dart` | Checks connectivity, delegates to the data source, converts `ServerException` → `Failure`. `CurrentUser()` falls back to the cached Supabase session when offline. |
| Data source | `features/auth/data/datasources/auth_remote_data_sources.dart` | Only layer that calls Supabase directly: `signInWithPassword`, `signUp` (+ inserts a row into the `users` table), `currentSession`, and a `profiles` table query for full user data |
| Usecases | `domain/usecases/user_sign_up.dart`, `user_sign_in.dart`, `current_user.dart` | One class per action, each just forwards to `AuthRepository` |
| Bloc | `presentation/bloc/auth_bloc.dart` | Events: `AuthSignUp`, `AuthLogin`, `AuthIsUserLoggedIn`. A shared `on<AuthEvent>` handler emits `AuthLoading()` first; each specific handler calls its usecase, folds the result, and on success also updates `AppUserCubit`. |

**Login flow, end to end:**

```
LoginPage → AuthBloc.add(AuthLogin) → UserLogin usecase → AuthRepositoryImp
  → (checks connectivity) → AuthRemoteDataSourcesImpl → Supabase auth
  → Either<Failure, User> bubbles back up
  → AuthBloc emits AuthSuccess + calls AppUserCubit.updateUser(user)
  → AppUserCubit emits AppUserLoggedIn
  → root BlocSelector swaps home screen to BlogPage
```

## Module: Blog

| Layer | File | Role |
|---|---|---|
| Contract | `features/blog/domain/repository/blog_repository.dart` | Declares `uploadBlog(...)` and `getAllBlogs()` |
| Impl | `features/blog/data/repository/blog_repository_impl.dart` | `uploadBlog` is a two-step process (see below); `getAllBlogs` delegates and wraps the result |
| Data source | `features/blog/data/datasources/blog_remote_data_source.dart` | `uploadBlogImage`, `uploadBlog`, `getAllBlogs` — the only layer touching Supabase |
| Usecases | `domain/useCases/upload_blog.dart`, `get_all_blogs.dart` | Thin wrappers around `BlogRepository` |
| Bloc | `presentation/bloc/blog_bloc.dart` | Events: `BlogUploadNewBlog`, `BlogFetchGetAllBlogs`. Same shared-loading-state pattern as `AuthBloc`. States: `BlogLoading`, `BlogFailure`, `BlogUploadSuccess`, `BlogDisplaySuccess(List<Blog>)` |

**Upload flow** (`BlogRepositoryImpl.uploadBlog`):
1. Check connectivity — fail fast if offline.
2. Build a `BlogModel` locally with a fresh UUID and an empty `imageUrl` (the id is needed before the image can be uploaded).
3. `uploadBlogImage` → uploads the file to the `blogs_images` Supabase Storage bucket, keyed by the blog id → returns a public URL.
4. `blogModel.copyWith(imageUrl: ...)` patches in the real URL.
5. `uploadBlog(blogModel)` → inserts the row into the `blogs` table.

**Fetch/display flow:**

```
BlogPage.initState → BlogBloc.add(BlogFetchGetAllBlogs) → GetAllBlogs usecase
  → BlogRepositoryImpl.getAllBlogs() → BlogRemoteDataSourceImpl.getAllBlogs()
  → supabase.from('blogs').select('*, profiles(name)')   // joins author name in one query
  → BlogModel.fromJson(...).copyWith(posterName: ...)     // author name comes back nested, re-injected
  → Either bubbles back up → BlogBloc emits BlogDisplaySuccess(blogs)
  → BlogPage renders a ListView of BlogCard widgets
```

**Navigating to the blog viewer:** tapping a `BlogCard` does `Navigator.push(context, BlogViewPage.route(blog))`, passing the already-fetched `Blog` object directly into the page constructor — **no second database call**. `BlogViewPage` renders the title, author (`posterName`), formatted date (`dd-MMM-yyyy` via `intl`), reading time (word count ÷ 225 wpm, `core/utils/calculate_read_time.dart`), the cover image (`Image.network(blog.imageUrl)`), and the full content.

## Dependency Injection

Everything is wired in `lib/init_depdencies.main.dart` using `get_it`. Each feature has an `_initX()` function that registers its dependency chain bottom-up:

```dart
void _initBlog() {
  serviceLocator
    ..registerFactory<BlogRemoteDataSource>(() => BlogRemoteDataSourceImpl(supabaseClient: serviceLocator()))
    ..registerFactory<BlogRepository>(() => BlogRepositoryImpl(serviceLocator(), serviceLocator()))
    ..registerFactory(() => UploadBlog(serviceLocator()))
    ..registerFactory(() => GetAllBlogs(serviceLocator()))
    ..registerLazySingleton(() => BlogBloc(uploadBlog: serviceLocator(), getAllBlogs: serviceLocator()));
}
```

Each `serviceLocator()` call resolves that dependency's own registration automatically — you declare "this type needs that type" and `get_it` figures out construction order. Blocs/Cubits are registered as **lazy singletons** (built once, state persists for the app's lifetime); everything below them (`repository`, `datasource`, `usecases`) is a **factory** (new instance per resolution).

`_initAuth()` follows the identical shape: `SupabaseClient` → `AuthRemoteDataSourcesImpl` → `AuthRepositoryImp` → three usecases → `AuthBloc`.

## Navigation

No router package — each page exposes a static `route()` factory returning a `MaterialPageRoute`, called via plain `Navigator.push`:

```dart
static route() => MaterialPageRoute(builder: (context) => const BlogPage());
```

`BlogPage` is the app's home screen once `AppUserCubit` reports a logged-in user; otherwise the root shows `LoginPage` (see `main.dart`).

## Getting Started

```bash
flutter pub get
flutter run
```

Requires a configured Supabase project (URL + anon key) with `blogs`, `profiles`/`users` tables and a `blogs_images` storage bucket — see `core/constants/constant.dart` for where credentials are wired in.
