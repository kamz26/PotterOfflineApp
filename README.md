# PotterOffline - Book Feed (Home Only)

## Overview
This is an offline-first iOS app that displays a list of Harry Potter books. It loads data from local storage (Core Data) first and syncs with a remote API when online. The app uses MVVM + Repository architecture for clean, testable design.

## Architecture
- **View**: SwiftUI (`PotterHomeView.swift`) - Displays the book list, search bar, pull-to-refresh, network status, and errors.
- **ViewModel**: `BookViewModel.swift` - Manages state, triggers sync, filters for search.
- **Repository**: `BookRepository.swift` - Orchestrates local and remote data sources. Handles offline-first logic and diff-based updates.
- **Local Data Store**: Protocol `LocalBookDataStore` implemented by `CoreDataLocalBookDataStore.swift` (uses Core Data). Designed to be swappable with SwiftData (e.g., create a new class implementing the protocol using `@Model` entities).
- **Remote Api Service**: `RemoteBookService.swift` - Service for fetching the books data.
- **Api Client**: `PotterApiClient.swift` - Fetches from API using URLSession.
- **Models**: `Book.swift` (Codable struct for API/local mapping).
- **Network**: `NetworkMonitor.swift` - Uses NWPathMonitor for online/offline status.
- **Image Caching**: `ImageCache.swift` - NSCache for images.
- **Core Data Stack**: `Persistence.swift` - Manages NSPersistentContainer.

Data Flow:
SwiftUI View → ViewModel → Repository → LocalStore (Core Data) / RemoteDataSource (API)

To replace Core Data with SwiftData:
1. Create a new `SwiftDataLocalBookDataStore` implementing `LocalBookDataStore`.
2. Use SwiftData `@Model` for BookEntity.
3. Inject the new store into the Repository.

## Setup Instructions
1. Open `PotterOffline.xcodeproj` in Xcode (15+).
2. Build and run on iOS 17+ simulator/device.
3. No dependencies; all built-in.
4. For testing offline: Use simulator's network settings or airplane mode.

## Features
- Offline-first: Loads cached books.
- Sync: Pull-to-refresh fetches API, updates only changed books.
- Search: Local filtering by title.
- Network indicator: Shows online/offline.
- Retry: 3 attempts on sync failure.
- Cached images: In-memory via NSCache.
- Errors: Alerts for no internet, sync failures.

## Unit Tests
- Run `PotterOfflineTests` target.
- Covers Repository (fetch/sync) and ViewModel (state updates).
