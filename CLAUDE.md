# CLAUDE.md - AI Assistant Guide for BaseMVVM

## Project Overview

BaseMVVM is an **iOS educational project** demonstrating MVVM architecture patterns in Swift. The project showcases best practices for building iOS applications with clean architecture, proper separation of concerns, and modern Swift patterns.

**Primary Purpose:** Educational reference for iOS development concepts
**Language:** Swift
**Platform:** iOS (targeting iOS 13+)
**Architecture:** MVVM (Model-View-ViewModel)
**Data Binding:** Closure-based callbacks

## Quick Reference

### Project Type
- **iOS Application** built with UIKit
- Uses **Storyboards and XIBs** for UI
- **No third-party dependencies** (pure Swift/UIKit)
- Scene-based lifecycle (SceneDelegate for iOS 13+)

### Key Features
- Fetches posts from JSONPlaceholder API
- Displays posts in a TableView
- Pull-to-refresh functionality
- Error state handling with retry mechanism
- Loading state with activity indicator

---

## Architecture & Patterns

### MVVM Implementation

This project uses **closure-based MVVM** without reactive frameworks like RxSwift or Combine.

#### Data Flow Pattern
```
View (ViewController) → ViewModel → NetworkManager → API
                ↑           ↓
            Closures    Data Updates
```

#### Binding Mechanism

**ViewModel exposes closures that View sets:**
```swift
// In ViewModel
var reloadTableView: (() -> Void)?
var showActivityIndicator: (() -> Void)?
var hideActivityIndicator: (() -> Void)?
var handleError: (() -> Void)?

// Property observer triggers callback
var postCellViewModels = [PostCellViewModel]() {
    didSet {
        reloadTableView?()
    }
}
```

**View Controller binds to these closures:**
```swift
viewModel.reloadTableView = { [weak self] in
    DispatchQueue.main.async {
        self?.tableView.reloadData()
    }
}
```

**CRITICAL:** Always use `[weak self]` in closure captures to prevent retain cycles!

---

## Directory Structure

```
BaseMVVM/
├── AppDelegate/
│   ├── AppDelegate.swift           # App lifecycle management
│   └── SceneDelegate.swift         # Scene lifecycle (iOS 13+)
│
├── Common/                         # Reusable components across features
│   ├── HandleErrorView.swift       # Custom error display view (XIB-based)
│   └── Extensions/
│       └── UITableView+ErrorView.swift  # Error handling for TableViews
│
├── Helpers/                        # Utility classes
│   └── HttpRequestHelper.swift     # HTTP request building & execution
│
├── Networking/                     # Network layer
│   └── NetworkManager.swift        # API client with protocol abstraction
│
├── Screens/                        # Feature modules (organized by screen)
│   └── Posts/                      # Posts feature (MVVM structure)
│       ├── Model/
│       │   └── PostsServerResponse.swift    # Codable models
│       ├── ViewModel/
│       │   ├── PostsViewModel.swift         # Screen-level ViewModel
│       │   └── PostCellViewModel.swift      # Cell-level ViewModel
│       └── View/
│           ├── PostsViewController.swift    # Main view controller
│           └── Cell/
│               └── PostTableViewCell.swift  # Custom table cell
│
├── Storyboards/
│   └── Base.lproj/
│       ├── Main.storyboard         # Main UI definitions
│       └── LaunchScreen.storyboard # Launch screen
│
└── Resources/
    └── Assets.xcassets             # Images, colors, icons
```

### Organization Principles

1. **Feature-based modules** - Each screen/feature in separate folder under `Screens/`
2. **MVVM layers** - Model, ViewModel, View folders within each feature
3. **Shared code** - Common views and extensions in `Common/`
4. **Infrastructure** - Networking and helpers at root level

---

## Core Components

### 1. Models (`Model/`)

**Purpose:** Data structures matching server responses

**Example:** `PostsServerResponse.swift`
```swift
struct PostServerResponse: Codable {
    let userID, id: Int
    let title, body: String

    enum CodingKeys: String, CodingKey {
        case userID = "userId"  // JSON key mapping
        case id, title, body
    }
}

typealias Posts = [PostServerResponse]
```

**Guidelines:**
- Use `Codable` for JSON parsing
- Define `CodingKeys` for camelCase/snake_case conversion
- Keep models as simple structs (no business logic)
- Use typealiases for clarity (`Posts = [PostServerResponse]`)

### 2. ViewModels (`ViewModel/`)

**Two-tier ViewModel structure:**

#### Screen-Level ViewModel
**File:** `PostsViewModel.swift`
**Responsibilities:**
- Orchestrate networking calls
- Manage loading/error states
- Transform models to cell ViewModels
- Cache data
- Expose closure-based callbacks

**Template:**
```swift
class PostsViewModel: NSObject {
    // Dependencies (protocol-based)
    private var networkManager: NetworkManagerProtocol

    // State callbacks
    var reloadTableView: (() -> Void)?
    var showActivityIndicator: (() -> Void)?
    var hideActivityIndicator: (() -> Void)?
    var handleError: (() -> Void)?

    // Data storage
    var posts = Posts()
    var postCellViewModels = [PostCellViewModel]() {
        didSet {
            reloadTableView?()
        }
    }

    // Initialization with dependency injection
    init(networkManager: NetworkManagerProtocol = NetworkManager()) {
        self.networkManager = networkManager
    }

    // Business logic methods
    func getPosts() {
        showActivityIndicator?()
        networkManager.getRequest { [weak self] success, results, error in
            // Handle response...
        }
    }
}
```

#### Cell-Level ViewModel
**File:** `PostCellViewModel.swift`
**Responsibilities:**
- Provide view-ready data for cells
- No business logic, just data formatting

**Template:**
```swift
struct PostCellViewModel {
    var title: String
    var body: String
}
```

**IMPORTANT:** Cell ViewModels should be lightweight structs, not classes.

### 3. Views (`View/`)

#### View Controllers
**File:** `PostsViewController.swift`
**Responsibilities:**
- Setup and bind to ViewModel
- Handle TableView delegation
- Update UI based on ViewModel callbacks
- Manage navigation

**Key Pattern:**
```swift
class PostsViewController: UIViewController {
    lazy var viewModel = {
        PostsViewModel()
    }()

    override func viewDidLoad() {
        super.viewDidLoad()
        initView()
        initViewModel()
    }

    func initViewModel() {
        // Bind closures
        viewModel.reloadTableView = { [weak self] in
            DispatchQueue.main.async {
                self?.tableView.reloadData()
            }
        }
        // ... other bindings

        // Trigger data fetch
        viewModel.getPosts()
    }
}
```

**CRITICAL RULES:**
- NEVER put business logic in ViewControllers
- NEVER make direct API calls from ViewControllers
- ALWAYS use `[weak self]` in closures
- ALWAYS dispatch UI updates to main thread

#### Table View Cells
**File:** `PostTableViewCell.swift`
**Pattern:**
```swift
class PostTableViewCell: UITableViewCell {
    // Static helpers for registration
    static var identifier: String {
        return String(describing: self)
    }
    static var nib: UINib {
        return UINib(nibName: identifier, bundle: nil)
    }

    // Outlets
    @IBOutlet weak var titleLabel: UILabel!
    @IBOutlet weak var bodyLabel: UILabel!

    // ViewModel binding with property observer
    var cellViewModel: PostCellViewModel? {
        didSet {
            titleLabel.text = cellViewModel?.title
            bodyLabel.text = cellViewModel?.body
        }
    }

    // Memory management
    override func prepareForReuse() {
        super.prepareForReuse()
        titleLabel.text = nil
        bodyLabel.text = nil
    }
}
```

**Cell Registration in ViewController:**
```swift
tableView.register(PostTableViewCell.nib,
    forCellReuseIdentifier: PostTableViewCell.identifier)
```

### 4. Networking Layer

#### Protocol-Based Architecture

**File:** `NetworkManager.swift`
```swift
protocol NetworkManagerProtocol {
    func getRequest(completion: @escaping (_ success: Bool,
                                           _ results: Posts?,
                                           _ error: String?) -> ())
}

class NetworkManager: NetworkManagerProtocol {
    func getRequest(completion: @escaping (Bool, Posts?, String?) -> ()) {
        HttpRequestHelper().GET(
            url: "https://jsonplaceholder.typicode.com/posts",
            params: ["": ""],
            httpHeader: .application_json
        ) { success, data in
            if success {
                do {
                    let model = try JSONDecoder().decode(Posts.self, from: data!)
                    completion(true, model, nil)
                } catch {
                    completion(false, nil, "Error: Trying to parse Posts to model")
                }
            } else {
                completion(false, nil, "Error: Posts GET Request failed")
            }
        }
    }
}
```

**Why protocols?**
- Enables dependency injection
- Facilitates unit testing with mock implementations
- Decouples ViewModel from concrete networking implementation

#### HTTP Request Helper

**File:** `HttpRequestHelper.swift`

**Features:**
- URLComponents for safe URL building
- Ephemeral session configuration (no disk caching)
- HTTP status code validation (200-299)
- Comprehensive error handling

**Usage:**
```swift
HttpRequestHelper().GET(
    url: "https://api.example.com/endpoint",
    params: ["key": "value"],
    httpHeader: .application_json
) { success, data in
    // Handle response
}
```

**Error Handling Points:**
1. Network errors (connection issues)
2. Missing data in response
3. Invalid HTTP status codes
4. JSON decoding failures

### 5. Common Components

#### HandleErrorView

**File:** `Common/HandleErrorView.swift`
**Type:** XIB-based custom view

**Usage:**
```swift
let errorView = HandleErrorView(frame: bounds)
errorView.titleLabel.text = "Error Title"
errorView.messageLabel.text = "Error message"
errorView.tryAgainAction = { [weak self] in
    self?.retryOperation()
}
```

**Features:**
- Customizable title, message, and image
- Optional retry button with closure callback
- Animated error icon
- Reusable across the app

#### UITableView Extension

**File:** `Common/Extensions/UITableView+ErrorView.swift`

**Purpose:** Simplified error state management for TableViews

**Usage:**
```swift
// Show error
tableView.setEmptyView(
    title: "Something unexpected happened.",
    message: "Please pull down to refresh to try again :)",
    messageImage: UIImage(named: "errorIcon"),
    action: { [weak self] in
        self?.retryFetch()
    }
)

// Restore normal state
tableView.restore()
```

---

## Naming Conventions

### Strict Naming Rules

| Component | Convention | Example |
|-----------|------------|---------|
| View Controllers | `[Feature]ViewController` | `PostsViewController` |
| Screen ViewModels | `[Feature]ViewModel` (plural) | `PostsViewModel` |
| Cell ViewModels | `[Feature]CellViewModel` (singular) | `PostCellViewModel` |
| Custom Cells | `[Feature]TableViewCell` | `PostTableViewCell` |
| Models | `[Feature]ServerResponse` | `PostServerResponse` |
| Managers | `[Purpose]Manager` | `NetworkManager` |
| Helpers | `[Purpose]Helper` | `HttpRequestHelper` |
| Protocols | `[ClassName]Protocol` | `NetworkManagerProtocol` |
| Extensions | `[ClassName]+[Feature]` | `UITableView+ErrorView` |

### Variables & Properties

```swift
// Collections: Plural
var posts: Posts
var postCellViewModels: [PostCellViewModel]

// Single items: Singular
var cellViewModel: PostCellViewModel?
var selectedPost: PostServerResponse?

// Booleans: Question form
var isLoading: Bool
var hasError: Bool

// Closures: Action-based
var reloadTableView: (() -> Void)?
var handleError: (() -> Void)?
```

---

## State Management

### Three Primary States

This app manages UI state through closures:

#### 1. Loading State
```swift
// ViewModel triggers
showActivityIndicator?()

// ViewController responds
viewModel.showActivityIndicator = {
    DispatchQueue.main.async { [weak self] in
        self?.activityIndicatorView.startAnimating()
        self?.tableView.isHidden = true
    }
}
```

#### 2. Success State
```swift
// ViewModel triggers (via didSet)
self.postCellViewModels = transformedData
// Automatically calls: reloadTableView?()

// ViewController responds
viewModel.reloadTableView = { [weak self] in
    DispatchQueue.main.async {
        self?.hideActivityIndicator?()
        self?.tableView.isHidden = false
        self?.tableView.reloadData()
    }
}
```

#### 3. Error State
```swift
// ViewModel triggers
if posts.count == 0 {
    handleError?()
}

// ViewController responds
viewModel.handleError = {
    DispatchQueue.main.async {
        self.tableView.setEmptyView(
            title: "Something unexpected happened.",
            message: "Please pull down to refresh to try again :)",
            messageImage: UIImage(named: "errorIcon"),
            action: { [weak self] in
                self?.tableView.restore()
                self?.initViewModel()  // Retry
            }
        )
    }
}
```

---

## Common Patterns & Best Practices

### 1. Memory Management

**ALWAYS use weak self in closures:**
```swift
// ✅ CORRECT
viewModel.reloadTableView = { [weak self] in
    DispatchQueue.main.async {
        self?.tableView.reloadData()
    }
}

// ❌ WRONG - Creates retain cycle!
viewModel.reloadTableView = {
    DispatchQueue.main.async {
        self.tableView.reloadData()
    }
}
```

### 2. Threading

**ALWAYS update UI on main thread:**
```swift
// ✅ CORRECT
DispatchQueue.main.async { [weak self] in
    self?.tableView.reloadData()
}

// ❌ WRONG - UI updates on background thread
self.tableView.reloadData()  // Called from network callback
```

### 3. Property Observers

**Use didSet for automatic updates:**
```swift
var postCellViewModels = [PostCellViewModel]() {
    didSet {
        reloadTableView?()  // Automatic notification
    }
}

var cellViewModel: PostCellViewModel? {
    didSet {
        titleLabel.text = cellViewModel?.title
        bodyLabel.text = cellViewModel?.body
    }
}
```

### 4. Dependency Injection

**Use protocol-based injection:**
```swift
// ✅ CORRECT - Testable
init(networkManager: NetworkManagerProtocol = NetworkManager()) {
    self.networkManager = networkManager
}

// ❌ WRONG - Hard dependency
init() {
    self.networkManager = NetworkManager()
}
```

### 5. Guard Statements

**Use guard for early exits:**
```swift
guard let cell = tableView.dequeueReusableCell(
    withIdentifier: PostTableViewCell.identifier,
    for: indexPath) as? PostTableViewCell else {
        fatalError("Cell not registered")
}

guard error == nil else {
    print("Error: \(error?.localizedDescription ?? "")")
    completion(false, nil)
    return
}
```

### 6. TableView Setup

**Standard configuration pattern:**
```swift
private func initView() {
    tableView.delegate = self
    tableView.dataSource = self
    tableView.separatorStyle = .singleLine
    tableView.tableFooterView = UIView()  // Hide empty rows
    tableView.allowsSelection = false
    tableView.rowHeight = UITableView.automaticDimension
    tableView.estimatedRowHeight = 130

    // Pull to refresh
    tableView.refreshControl = UIRefreshControl()
    tableView.refreshControl?.addTarget(
        self,
        action: #selector(callPullToRefresh),
        for: .valueChanged
    )

    // Register cells
    tableView.register(
        PostTableViewCell.nib,
        forCellReuseIdentifier: PostTableViewCell.identifier
    )
}
```

### 7. Pull-to-Refresh

**Reuse existing initialization:**
```swift
@objc func callPullToRefresh() {
    self.initViewModel()  // Don't duplicate logic
}

// In initViewModel(), stop refresh control
viewModel.hideActivityIndicator = { [weak self] in
    DispatchQueue.main.async {
        self?.tableView.refreshControl?.endRefreshing()
        self?.activityIndicatorView.stopAnimating()
    }
}
```

---

## Development Workflows

### Adding a New Feature Screen

Follow these steps to maintain consistency:

#### 1. Create Directory Structure
```
Screens/[FeatureName]/
├── Model/
│   └── [Feature]ServerResponse.swift
├── ViewModel/
│   ├── [Feature]ViewModel.swift
│   └── [Feature]CellViewModel.swift (if using TableView/CollectionView)
└── View/
    ├── [Feature]ViewController.swift
    └── Cell/ (if needed)
        └── [Feature]TableViewCell.swift
```

#### 2. Create Model (Codable struct)
```swift
struct FeatureServerResponse: Codable {
    let id: Int
    let name: String
    // Add CodingKeys if needed for JSON mapping
}

typealias Features = [FeatureServerResponse]
```

#### 3. Create Cell ViewModel (if applicable)
```swift
struct FeatureCellViewModel {
    var title: String
    var subtitle: String

    init(model: FeatureServerResponse) {
        self.title = model.name
        self.subtitle = "ID: \(model.id)"
    }
}
```

#### 4. Create Screen ViewModel
```swift
class FeatureViewModel: NSObject {
    // Dependencies
    private var networkManager: NetworkManagerProtocol

    // Callbacks
    var reloadTableView: (() -> Void)?
    var showActivityIndicator: (() -> Void)?
    var hideActivityIndicator: (() -> Void)?
    var handleError: (() -> Void)?

    // Data
    var features = Features()
    var featureCellViewModels = [FeatureCellViewModel]() {
        didSet {
            reloadTableView?()
        }
    }

    init(networkManager: NetworkManagerProtocol = NetworkManager()) {
        self.networkManager = networkManager
    }

    func getFeatures() {
        showActivityIndicator?()
        // Make API call, transform data, update featureCellViewModels
    }
}
```

#### 5. Create ViewController
```swift
class FeatureViewController: UIViewController {
    lazy var viewModel = {
        FeatureViewModel()
    }()

    override func viewDidLoad() {
        super.viewDidLoad()
        initView()
        initViewModel()
    }

    func initView() {
        // Setup UI
    }

    func initViewModel() {
        // Bind closures
        viewModel.reloadTableView = { [weak self] in
            DispatchQueue.main.async {
                self?.tableView.reloadData()
            }
        }
        // ... other bindings

        viewModel.getFeatures()
    }
}
```

#### 6. Add to Storyboard
- Add new ViewController scene
- Set custom class to `FeatureViewController`
- Create outlets and segues as needed

### Extending NetworkManager

**Add new endpoint:**

1. **Update protocol:**
```swift
protocol NetworkManagerProtocol {
    func getRequest(completion: @escaping (Bool, Posts?, String?) -> ())
    func getFeatures(completion: @escaping (Bool, Features?, String?) -> ())
}
```

2. **Implement in NetworkManager:**
```swift
func getFeatures(completion: @escaping (Bool, Features?, String?) -> ()) {
    HttpRequestHelper().GET(
        url: "https://api.example.com/features",
        params: ["": ""],
        httpHeader: .application_json
    ) { success, data in
        if success {
            do {
                let model = try JSONDecoder().decode(Features.self, from: data!)
                completion(true, model, nil)
            } catch {
                completion(false, nil, "Error parsing features")
            }
        } else {
            completion(false, nil, "Error: Features GET request failed")
        }
    }
}
```

### Adding Reusable Components

**For views used across multiple features:**

1. Create in `Common/` directory
2. If XIB-based, follow `HandleErrorView` pattern
3. If code-based, create simple UIView subclass
4. Document usage in comments

**For extensions:**

1. Create in `Common/Extensions/`
2. Use naming: `[ClassName]+[Feature].swift`
3. Keep focused on single responsibility
4. Add inline documentation

---

## Testing Considerations

### Protocol-Based Testing

The use of protocols enables easy mocking:

```swift
class MockNetworkManager: NetworkManagerProtocol {
    var shouldSucceed = true
    var mockData: Posts?

    func getRequest(completion: @escaping (Bool, Posts?, String?) -> ()) {
        if shouldSucceed {
            completion(true, mockData, nil)
        } else {
            completion(false, nil, "Mock error")
        }
    }
}

// In tests
let mockManager = MockNetworkManager()
mockManager.mockData = [PostServerResponse(userID: 1, id: 1, title: "Test", body: "Test")]
let viewModel = PostsViewModel(networkManager: mockManager)
```

### What to Test

**ViewModels (unit tests):**
- Data transformation logic
- State management (callbacks triggered correctly)
- Error handling
- Empty state handling

**NetworkManager (integration tests):**
- API contract adherence
- Error handling
- JSON parsing
- HTTP status code handling

**ViewControllers (UI tests):**
- TableView displays data
- Pull-to-refresh works
- Error state shown correctly
- Navigation flows

---

## Common Tasks for AI Assistants

### Debugging Network Issues

**Check these locations in order:**

1. **HttpRequestHelper.swift:45-60** - HTTP status code validation
2. **NetworkManager.swift:15-25** - JSON decoding
3. **PostsViewModel.swift:35** - Empty data check
4. **PostsViewController.swift:40-50** - Error closure binding

### Adding New UI Elements

**Follow this pattern:**

1. Add to Storyboard/XIB
2. Create IBOutlet in ViewController/Cell
3. Update in `initView()` or cell's `didSet`
4. NEVER update UI outside main thread

### Modifying API Responses

**Required changes:**

1. **Model** - Update `CodingKeys` and properties
2. **Cell ViewModel** - Update displayed fields
3. **ViewModel** - Update transformation logic
4. **Cell** - Update outlets and binding

### Improving Error Handling

**Current pattern:**
```swift
completion(false, nil, "Generic error message")
```

**Enhanced pattern:**
```swift
enum NetworkError: Error {
    case invalidURL
    case noData
    case decodingFailed(Error)
    case httpError(Int)
}

completion(.failure(.decodingFailed(error)))
```

---

## Known Patterns to Preserve

### 1. Lazy ViewModel Initialization
```swift
lazy var viewModel = {
    PostsViewModel()
}()
```
**Why:** Allows configuration after initialization

### 2. Static Cell Identifiers
```swift
static var identifier: String { return String(describing: self) }
```
**Why:** Single source of truth, prevents typos

### 3. Ephemeral URLSession
```swift
URLSessionConfiguration.ephemeral
```
**Why:** No disk caching, suitable for this educational project

### 4. TableView Footer Trick
```swift
tableView.tableFooterView = UIView()
```
**Why:** Hides separators for empty rows

### 5. Property Observer Chaining
```swift
var postCellViewModels = [PostCellViewModel]() {
    didSet { reloadTableView?() }
}
```
**Why:** Automatic UI updates without manual calls

---

## Potential Improvements (Future Considerations)

### Modernization Opportunities

1. **Async/Await** (Swift 5.5+)
   - Replace completion handlers with async/await
   - Cleaner error handling with throws

2. **Combine Framework**
   - Replace closures with publishers
   - Better composition of async operations

3. **SwiftUI**
   - Gradual migration to SwiftUI views
   - Native data binding with @Published

4. **Result Type**
   - Replace `(Bool, Data?, Error?)` tuples
   - More type-safe error handling

5. **Persistence Layer**
   - Add Core Data or UserDefaults caching
   - Offline support

6. **Pagination**
   - Handle large datasets
   - Infinite scrolling

### Architecture Evolution

**Current:** Simple closure-based MVVM
**Could evolve to:**
- MVVM-C (Coordinator pattern for navigation)
- Redux-like state management
- Clean Architecture with Use Cases

**BUT:** Keep changes aligned with educational purpose!

---

## Git Workflow

### Branch Strategy

- Main branch: `main` or `master`
- Feature branches: `claude/[session-id]`
- Always develop on designated feature branch
- Push with: `git push -u origin [branch-name]`

### Commit Message Style

Based on recent commits:
```
Update README.md
Add feature: Posts screen with MVVM
Fix: Network error handling
Refactor: Extract common error view
```

**Keep commits:**
- Concise (1-2 lines)
- Descriptive of change
- Focused on single concern

---

## API Reference

### Current Endpoint

**Base URL:** `https://jsonplaceholder.typicode.com/`

**Posts Endpoint:**
- URL: `/posts`
- Method: GET
- Response: Array of posts

**Response Schema:**
```json
[
  {
    "userId": 1,
    "id": 1,
    "title": "Post title",
    "body": "Post body content"
  }
]
```

---

## File Reference Guide

### Critical Files to Understand

| File | Purpose | Lines of Interest |
|------|---------|-------------------|
| `PostsViewModel.swift` | Core MVVM logic | 15-50 (callbacks, data transform) |
| `NetworkManager.swift` | API abstraction | 10-30 (request handling) |
| `HttpRequestHelper.swift` | HTTP utilities | 25-60 (URL building, error handling) |
| `PostsViewController.swift` | UI controller | 30-70 (closure binding, TableView) |
| `UITableView+ErrorView.swift` | Error display | 10-30 (error view management) |

### When Modifying...

**Data models:** Check `PostsServerResponse.swift` CodingKeys
**API calls:** Update `NetworkManagerProtocol` and implementation
**UI states:** Modify closures in ViewModel and bindings in ViewController
**Cell appearance:** Edit XIB and `PostTableViewCell` outlets
**Error messages:** Update `UITableView+ErrorView` or `HandleErrorView`

---

## AI Assistant Guidelines

### DO:
- ✅ Follow existing naming conventions exactly
- ✅ Use `[weak self]` in ALL closures
- ✅ Dispatch UI updates to main thread
- ✅ Create protocol-based dependencies
- ✅ Keep ViewModels testable (no UIKit imports)
- ✅ Preserve MVVM separation strictly
- ✅ Use property observers for reactive updates
- ✅ Add inline documentation for complex logic
- ✅ Handle error states gracefully
- ✅ Clean up resources in `prepareForReuse()`

### DON'T:
- ❌ Put business logic in ViewControllers
- ❌ Make direct API calls from Views
- ❌ Create retain cycles with strong self captures
- ❌ Update UI from background threads
- ❌ Ignore error handling
- ❌ Use force unwrapping (!) without guard/fatalError
- ❌ Add external dependencies without discussion
- ❌ Break MVVM pattern for convenience
- ❌ Create god classes (keep responsibilities focused)
- ❌ Forget to stop activity indicators/refresh controls

### When In Doubt:
1. Look at existing `Posts` feature as template
2. Follow same patterns and structure
3. Preserve educational clarity
4. Keep code simple and readable
5. Document architectural decisions

---

## Quick Problem-Solving

### TableView not showing data?
1. Check `reloadTableView` closure is set
2. Verify `postCellViewModels` is populated
3. Confirm `tableView.reloadData()` on main thread
4. Check cell registration with correct identifier

### Network request failing?
1. Check URL in `NetworkManager`
2. Verify model `CodingKeys` match JSON
3. Check HTTP status code handling in `HttpRequestHelper`
4. Look for error messages in console

### Memory leak?
1. Search for closures missing `[weak self]`
2. Check ViewController → ViewModel → Closure cycle
3. Verify cell ViewModels are structs (not classes)

### UI not updating?
1. Confirm `DispatchQueue.main.async` for UI calls
2. Check closure is actually invoked (add print statement)
3. Verify property `didSet` is triggering
4. Check view is not hidden or alpha = 0

---

## Summary

BaseMVVM is a **clean, educational iOS project** demonstrating MVVM architecture with closure-based data binding. It prioritizes:

- **Clarity** over cleverness
- **Simplicity** over scalability
- **Best practices** over quick hacks
- **Education** over production-readiness

When working with this codebase, maintain these principles and follow established patterns to keep the project consistent and learnable for others.

---

**Last Updated:** 2025-11-26
**Target iOS Version:** iOS 13+
**Swift Version:** Swift 5.x
**Xcode Version:** Xcode 12+
