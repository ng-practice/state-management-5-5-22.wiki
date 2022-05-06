## 1. Setup
> 5min

- Install @ngrx/store with	`ng add @ngrx/store`.
- Install @ngrx/store-devtools with `ng add @ngrx/store-devtools`.

- Open _app.module.ts_ and have a look on the modules automatically set up for you.
  
- Make sure having Redux Devtools installed in your Browser ([Chrome](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=en), [Firefox](https://addons.mozilla.org/de/firefox/addon/reduxdevtools/)).

## 2. Dispatch an Action
> 10min

- Create a new directory _book/store/_.
- Create the file _store/book-collection.actions.ts_.
- Create the action `createBookStart` that requires the property _{ book: Book}_.
- Make sure that the action is exported.
- Open _book-new.component.ts_
- Inject the _Store_
- Dispatch `createBookStart` in the method `create`
- Open Redux DevTools in your browser.
- Make sure that the dispatched action appears in the action log.
- Take some time to have a look what features the DevTools have.

* This task also has a bonus part.

### Hint

```ts
// book-new.component.ts
import { Store } from '@ngrx/store';

this.store.dispatch(createBookStart());
```

### Bonus

__Replace relative import paths with path-alias__

- Create a barrel file (index.ts) inside _store/book_
- Make the barrel file export _book-collection.actions.ts_
- Open the root-_tsconfig.json_
- Add the path alias __@store/book__ that points to _./src/app/book/store/index_
- Update the import-path of createBookStart to use __@store/book__ instead of the relative path.

```json
"paths": {
  "@store/book": ["./src/app/book/store/index"]
}
```

```ts
import { createBookStart } from '@store/book';
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/dd298ee489bd9f1a1039c4da913775881c93c732)

## 3. Reducer
> 10min

__Introduce Reducer__

- Create a new file `book/store/book-collection.slice.ts`.
- Create and export the interface `BookCollectionSlice` specifying the shape of your state slice.
- Create a new file `book/store/book-collection.reducer.ts`.
- Create a reducer function using _createReducer_.
- Specify an initial state.
- Handle the action `createBookStart`.
- Add the book provided by the action to a list.
- Keep in mind that list operations have to be immutable.
- Register the reducer in `book.module.ts` by adding `StoreModule.forFeature`.
- Specify a name for the feature containing the book state.
- Export the name in its own file `book/store/book.feature.ts` because we need to reuse the feature name later on.

__Manual Test__
- Return to your application.
- Create a new book in the form
- Submit the form
- Check the Redux DevTools
- Expect to see the dispatched action `createBookStart` to have changed the state by adding a book to the state. 

### Hint

```ts
// book.feature.ts
export const bookFeatureName = 'book';

// book-collection.slice.ts
export interface BookCollectionSlice {
  entities: ReadonlyArray<Book>;
}

// book-collection.reducer.ts
import { createReducer } from '@ngrx/store';

export  const bookCollectionReducer = createReducer(/* ... */)

// book.module.ts
StoreModule.forFeature(bookFeatureName, { bookCollection: bookCollectionReducer })
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/6d9466aacc8cccdc0734968f7410ad749a777bee)

## 4. Store Select

- Open _book-list.component.ts_
- Inject the `Store`
- Use the Store selecting the books instead of using the `BookApiService`

> _Now, we are disconnected from the API. Later on we will load the books via HTTP again._

- Create a new book.
- After navigating back to the book list you should see the created book selected from the store.

### Hint
> 5min

__Current shape of the Store__

```js
{
  book: {                    // feature name
    bookCollection: {        // slice
      entities: []           // data
    }
  }
}
```

__Select data__

```ts
this.store.select(state => state.<feature name>.<slice>.<data>)
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/3879c7bd438e11a216848904021bb8d03d4ee8cf)

## 5. Selector
> 5min

- Open the file _book/store/book.feature.ts_
- Create a feature selector using the constant specifying the feature name.
- Create the file _'book/store/book-collection.selectors.ts'_.
- Import the feature selector from _book.feature.ts_
- Create a selector providing the books of the store slice.
- Open the file _book/book-list.component.ts_
- Use the selector you have created instead of the inline projection function

- Create a new book.
- After navigating back to the book list, you should see the created book selected from the store.

### Hint

```ts
import { createFeatureSelector, createSelector } from '@ngrx/store';

createFeatureSelector<{ bookCollection: BookCollectionSlice }>(bookFeatureName);

createSelector();
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/e713183778b4b71377dd6ed33be33f1dc21affba)

## 6. Selectors with Parameters
> 10min

- Open _book/store/book-collection.selectors.ts_.
- Add the selector `bookByIsbn` that accepts an _ISBN_ as parameter.
- Make the selector returning one book that has the given _ISBN_.

- Open _book-details.component.ts_.
- Update initialization of `book$` by selecting the book from the store instead of using `BookApiService`.
- Use the selector `bookByIsbn`

> _This task has a bonus part_

### Hint

```ts
// book-collection.selectors.ts
export const bookByIsbn = (isbn: string) =>
  createSelector(<reuse the selector you have written to select the books>, books => books.find(book => book.isbn === isbn));

// fragment from book-details.component.ts
switchMap(params => this.store.select(bookByIsbn(params.isbn)))
```

### Bonus

- Use the selector `bookByIsbn` in _book-edit.component.ts_, too.

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/ec5d69751eeb4192d672ab32d3f69d2ce1b7c5da)

## 7. ActionReducerMap<T>
> 5min

- Open _book/store/book.feature.ts_.
- Add the intrerface `BookState` representing the shape of the book-feature.
- Assign `ActionReducerMap<BookState>` to an exported const named `bookReducers`, collecting all reducers of the book-feature.

- Update the feature-selector to use the interface `BookState` instead of the inline typing.

- Open _book.module.ts_.
- Update the `StoreModule.forFeature`-declaration to use `bookReducer`, replacing the inline configuration for reducers.

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/fcbedbf1340b7bf2520bbc45a38eb6b831280c68)

## 8. Effects I
> 10min

- Install _@ngrx/effects_ by executing `ng add @ngrx/effects`.
- Check if the installation was successful by having a look at _app.module.ts_.
  - You should see _EffectsModule.forRoot([])_

- Open _book/store/book-collection.actions.ts_
- Create the action `loadBookStart`, being used to send a GET-Request to the API.
- Create the action `loadBookComplete`, being used to react to the response of the API.

- Create the file _book/store/book-collection.effects.ts_
- Implement the effect `load` that uses _BookApiService_ to load all books.
- Return the action `loadBookComplete`, when the books have been loaded successfully.
- Register _BookCollectionEffects_ in _book.module.ts_ by adding `EffectsModule.forFeature([BookCollectionEffects])`.

- Open _book/store/book-collection.reducer.ts_.
- Update the reducer function handling the action `loadBookComplete`.
  - It should save the books coming from the API to the store.

- Open _book.component.ts_.
- Dispatch the action `loadBookStart` triggering the GET-Request loading all books.

- Visit your app again.
- Check if the books are loaded instantly when you visit the book list.

### Hint

```typescript
// actions
export const loadBooksStart = createAction('[Book] Load Books Started');
export const loadBooksComplete = createAction('[Book] Load Books Completed', props<{ books: Book[] }>());
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/ebebd0cbc95f4b3ce4b09591d3326f25a464db9e)

## 9. Effects II
> 15min

- Implement the feature "Create Book" using the NgRx infrastructure.

### Hint

```
export const createBookComplete = createAction('[Book] Create Book Completed', props<{ book: Book }>());
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/0ea14cb34bdf1f5836570f369d67c4393fe39011)

### 10. Effects III
> 10min

- Implement the feature "Update Book" using the NgRx infrastructure.
- Implement the feature "Delete Book" using the NgRx infrastructure.

### Hint

```ts
export const deleteBookStart = createAction('[Book] Delete Book Started');
export const deleteBookComplete = createAction('[Book] Delete Book Completed', props<{ bookIsbn: string }>());

export const updateBookStart = createAction('[Book] Update Book Started', props<{ patch: Book }>());
export const updateBookComplete = createAction('[Book] Update Book Completed', props<{ update: Book }>());
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/c82adde9d9c91b96b3b4e456b0a5b2855cb4f815)

## 11. Entity
> 10min

- Install NgRx Entity by executing `ng add @ngrx/entity`.
- Update the interface `BookCollectionSlice` to extend `EntityState<Book>`.
- Update the reducer `bookCollectionReducer` using the _EntityAdapter_-Methods _getInitialState, addOne, updateOne, removeOne, setAll_. 
- Use the selector `selectAll` of the entityAdapter for the selector `bookCollection`

### Hint

```ts
// book-collection.slice.ts
export type BookCollectionSlice = EntityState<Book>;

// book-collection.reducer.ts
const adapter = createEntityAdapter<Book>({ selectId: model => model.isbn });
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/6fd835bdf3825bcf44eb4b463a65660fcd45944d)

## 12. Router Store
> 10min

- Install the RouterStore by executing `ng add @ngrx/router-store`
- Register the RouterStore's reducer in _app.module.ts_: `StoreModule.forRoot({ router: routerReducer }, { /* ... */ })`
- Create the file _app/store/router/router.selectors.ts_
- Reexport all RouterStore's selctors (see: [NgRx Docs | Selectors](https://ngrx.io/guide/router-store/selectors))

- Open _book/store/book-collection.selectors.ts_
- Update `bookByIsbn` to use the RouterStore's selector `selectRouteParam('isbn')`
  - Therefore you need to compose two selectors: _bookCollection & selectRouteParam_
  - This means `bookByIsbn` no longer takes a parameter because we now get the route parameter from the Store.
- Update all usages of `bookByIsbn`
- Remove the `ActivatedRoute`-Service from the respective components.

> _Notice that each component that is fully migrated has only one dependency, the Store._

### Hint
You can updating the effects as well retrieving the `params` from the store as well.

```ts
 // ...
 concatLatestFrom(() => this.store.select(selectRouteParam('isbn'))),
 exhaustMap(([, bookIsbn]) => this.bookApi.delete({ bookIsbn }),
```

### Bonus

__Replace relative import paths with path-alias__

- Create a barrel file (index.ts) inside _app/store/router_.
- Make the barrel file export router-store-related files.
- Open the root-_tsconfig.json_.
- Add the path alias __@store/router__ that points to _./src/app/store/router/index_.
- Update relevant import-paths.

```json
"paths": {
  "@store/router": ["./src/app/store/router/index"]
}
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/e157b7cea9bebb704f5e7024157c5c8c788dff38)

## 13. Mock Selector
> 10min

- Open _book-list.component.spec.ts_.
- Write a test ensuring that books are rendered in the template
- Therefore, mock the selector to return a collection of fake books.

> _Ressource: [NgRx Testing](https://ngrx.io/guide/store/testing#using-mock-selectors)_

### Hint

```ts
import { MockStore, provideMockStore } from '@ngrx/store/testing';

providers: [provideMockStore()],
 
store = TestBed.inject(MockStore);
store.overrideSelector(bookCollection as any, [new BookNa()]);
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/a14c801d0dd12ff1a969eceb8105958ec188f325)

## 14. Test | Action - Effect - Reducer - Selector 

- Create _book/store/book-collection.effects.spec.ts_
- Write a test verifying that dispatching `createBookStart` ends up in caching the created book in the Store.
- The flow of the test could be
  - Set up a mock for the BookApiService
  - Configure the TestBed to import EffectsModule.forRoot, StoreModule.forRoot, StoreModule.forFeature.
  - Dispatch the action createBookStart with a mocked book
  - Use the selector bookCollection to query the books of the store
  - Assert that the dispatched book is part of the collection

### Hint
> 15min

```ts
// Service Mock
bookApiMock = jasmine.createSpyObj<BookApiService>(['create']);
bookApiMock.create.and.returnValue(of(book));

// TestBed
TestBed.configureTestingModule({
  imports: [
    RouterTestingModule,
    EffectsModule.forRoot([BookCollectionEffects]),
    StoreModule.forRoot({}),
    StoreModule.forFeature(bookFeatureName, bookReducers)
  ],
  providers: [{ provide: BookApiService, useFactory: () => bookApiMock }]
});

// Act
store.dispatch(createBookStart({ book }));

// Assertion
store.select(bookCollection).subscribe(books => {
  expect(books).toContain(book);
  done();
});
```

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/eda02720e3a9512d382a6afcb08a5663d1870927)

## 15 Test | Reducer
> 10min

- Create the file _book/store/book-collection.reducer.spec.ts_
- Write a test ensuring that action `bookCreateComplete` adds a book to the store.

> _This task contains a bonus part._

### Hint

```ts
const initialState: EntityState<Book> = { entities: {}, ids: [] };
const action = createBookComplete({ book });
const state = bookCollectionReducer(initialState, action);
```

### Bonus

- Write tests for every action handled by `bookCollectionReducer`.

[Solution](https://github.com/ng-practice/state-management-5-5-22/commit/fc08865d33cf3e590d71e54089046e0b5c409300)

## 16. Workspace

- Migrate to NX
- If you are using path aliases, you need to update them manually
- Create an App-Library for books


### Hint

```bash
 npx @angular/cli add @nrwl/angular
``` 

```diff
"paths": {
-      "@store/book": ["./src/app/book/store/index"],
-      "@store/router": ["./src/app/store/router/index"]
+      "@store/book": ["./apps/workshop/src/app/book/store/index"],
+      "@store/router": ["./apps/workshop/src/app/store/router/index"]
    },