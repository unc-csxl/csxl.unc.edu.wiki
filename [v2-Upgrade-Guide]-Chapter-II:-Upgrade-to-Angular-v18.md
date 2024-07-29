This chapter will discuss the changes made to the Angular we use in the CSXL site since our upgrade to its latest version.

# Introduction to Reactive Objects using Angular Signals <a name="ch1"></a>

One of the most significant changes in the Angular upgrade transforms how we deal with ***"reactive objects"*** in our Angular components and services. Reactive objects allow us to create objects in our *component TS* code such that, when its value changes, the screen automatically updates to reflect its new value.

Consider the following example. On the CSXL site, the site admin is able to *create, edit, and delete* the organizations that appear on the Organizations page. On this admin page, there is a "Delete" button next to every organization. When we press this button, we want to (1) delete the organization via an API call, then (2) update the page to no longer show the deleted organization.

Consider the following component:

<table>
 <tr><th width="520">`OrganizationAdminComponent` - TS</th><th width="520">`OrganizationAdminComponent` - HTML</th></tr>
<tr>
<td>
 
```ts
@Component(...)
class OrganizationAdminComponent {

  // Store the list of organizations
  organizations: Organization[];

  // ... (many items omitted)

  deleteOrganization(slug: string) {
    this.http.delete('/api/organizations/' + slug)
      .subscribe((newOrgList) => {
        this.organizations = newOrgList;
      });
  }
}
```

</td>
 <td>
  
```html
<div>
  <organization-card
    *ngFor="let organization of organizations"
    [organization]="organization"
  />
</div>
```

</td>
</tr>
</table>

This seems simple enough, however in this situation, you would likely notice that the page's content does not update. Many students in COMP 423, my group included, would resort to calling a redirect here, refreshing the page and causing the data to properly update. However, this is a bad user experience, as the screen redirects and flashes white for a few milliseconds after every deletion.

We wanted a way to ensure that we could upate this data and that the UI updates accordingly without having to refresh the page.

This is where the infamous **`RxObject`** was born. You can find the code for `RxObject` [here](https://github.com/unc-csxl/csxl.unc.edu/blob/v1.7.0/frontend/src/app/rx-object.ts).

## Recap of `RxObject`

`RxObject` abstracted a RxJS `Observable`, exposed via the object's `.value$` field, to which frontend UI could subscribe to. `RxObject` also encapsulated a `ReplaySubject` object, which would hold the current state ("value") that the object should be storing.

Recall the relationship between *subjects* and *observers* in COMP 301. Observers *observe* the subject for changes. Whenever the subject changes, observers (those observing) are notified of these changes.

In a more colloquial example, consider a live scoreboard beween UNC and Duke. In this case, the subject would be the scoreboard and the observers are the spectators. Whenever UNC scores, the scoreboard updates, and the observers / spectators are notified of a change in the score.

In RxJS, a `ReplaySubject` is a special type of subject that essentially *replays*, or repeats, whenever a new observer begins to observe it. In our basketball example, this is equivalent to a friend arriving late to the game, but still being able to see the score. Even though the scoreboard only updates whenever a basketball player scores, the current score is still visible on the screen even if changes are not occuring to the score at the moment.

In `RxObject`, the `ReplaySubject` was essentially like the scoreboard that that preserved the current state, or value, that the object was supposed to hold. Then, the `Observable`, which was defined as `value$: Observable<T> = this.subject.asObservable();`, could be subscribed to by the UI to await changes in the subject's value. Any time the value stored by the `ReplaySubject` changed, anyone subscribed to the `.value$` observable would recieve the new update.

`RxObject` was also an *abstract class* that had to be implemented differently depending on the type of value stored. For example, to solve the organization list problem, a [separate `RxOrganizationList` class](https://github.com/unc-csxl/csxl.unc.edu/blob/ff80dd5535d910d84639d036ac01115db7aed89c/frontend/src/app/organization/rx-organization.ts#L13-L32
) was created. This object would then encapsulate a value of type `Organization[]`.

Our example from above can be rewritten using `RxOrganizationList`:
<table>
 <tr><th width="520">`OrganizationAdminComponent` - TS</th><th width="520">`OrganizationAdminComponent` - HTML</th></tr>
<tr>
<td>
 
```ts
@Component(...)
class OrganizationAdminComponent {

  // Store a reactive list of organizations
  organizations: RxOrganizationList;

  // ... (many items omitted)

  deleteOrganization(slug: string) {
    this.http.delete('/api/organizations/' + slug)
      .subscribe((_) => {
        this.organizations.removeOrganization(slug);
      });
  }
}
```

</td>
 <td>
  
```html
<div>
  <organization-card
    *ngFor="let organization of
      (organizations.value$ | async)"
    [organization]="organization"
  />
</div>
```

</td>
</tr>
</table>

This solution worked, and despite its verbosity, was our preferred solution for creating reactive objects in our codebase whenever we needed our pages to dynamically update. However, as of the newest version of Angular, there is now a better built-in way that transforms how we define and interact with reactive objects. This construction is called the Angular Signal.

## Introduction to Angular Signals

**Angular Signals** are the new easy, preferred way to create reactive objects. They are super easy to set up and to use in both components and services. Signals wrap around a value and notifies consumers (the UI) when that value changes. Signals can also contain any value, eliminating the need to create implementing subclasses (like we had to do with `RxObject`). Signals may be either writable (`WritableSignal` or read-only `Signal`).

Creating a signal is easy. We use the built-in `signal()` wrapper and specify an initial value. We can change the value of a writable signal later using the `.set()` method. Signals also have a `.update()` method which allows us to mutuate its value in a closure.

<table>
 <tr><th width="520">Creating a Signal</th></tr>
<tr>
<td>
 
```ts
// Creates a signal with an initial value of 3
myReactiveNumber: WritableSignal<number> = signal(3);
// Sets the signal (notifying all consumers)
myReactiveNumber.set(8);
// Mutates the signal's value (notifying all consumers)
myReactiveNumber.update(value => value + 1);
```
 
</td>
</tr>
</table>

Signals also have a built-in getter method which makes it extremely easy to unwrap and access its value underneath. For this, we simply call our signal like a function:

<table>
 <tr><th width="520">Reading From a Signal</th></tr>
<tr>
<td>
 
```ts
// Creates a signal with an initial value of 3
myReactiveText: WritableSignal<string> = signal("Hello, world!");
// Read the value from the signal
myReactiveText();

```
 
</td>
</tr>
</table>

With all of this, signals would make our organizations admin feature extremely easy to set up. Here it is in action:

<table>
 <tr><th width="520">`OrganizationAdminComponent` - TS</th><th width="520">`OrganizationAdminComponent` - HTML</th></tr>
<tr>
<td>
 
```ts
@Component(...)
class OrganizationAdminComponent {

  // Store the list of organizations
  organizations: WritableSignal<Organization[]> = signal([]);

  // Constructor (Sets the initial organizations value)
  constructor( ... ) {
    this.http.get<Organization[]>('/api/organizations')
      .subscribe((orgs) => {
        this.organizations.set(orgs);
      });
  }

  // ... (many items omitted)

  // Deletes an organization
  deleteOrganization(slug: string) {
    this.http.delete('/api/organizations/' + slug)
      .subscribe((newOrgList) => {
        this.organizations.update((orgs) =>
            return orgs.filter((o) => o.slug != slug);
        );
      });
  }
}
```

</td>
 <td>
  
```html
<div>
  <organization-card
    *ngFor="let organization
      of organizations()"
    [organization]="organization"
  />
</div>
```

</td>
</tr>
</table>

## Signals in Services

**Signals can also be placed in services** where having a consistent, single source of truth about the state of data across components is preferred. In the real refactor for the Organizations feature, the signal that stores the list of organizations is placed inside of the service. There are a few benefits of this:

* Service CRUD methods can mutate the signal's value on its own, preventing messy component code.
* Widgets on the admin page are also able to easily access the most up-to-date organizations list.
* The organization data is shared between the regular organization page and the admin page.
* The API no longer has to query every time the regular organizations page loads (it can just use the value in the signal).
* If two tabs are open on your computer, one with the admin page and the other with the regular organization page, modifying an organization as an admin will automatically update the data on the main page without having to refresh.

To promote a good separation of concerns and encapsulation, it is recommended that public signal properties of services are accessible as ***read-only*** by components. Components should call service methods that mutate a signal's value, not change it directly. This has been done [here](https://github.com/unc-csxl/csxl.unc.edu/blob/82885ede514faec99c2a93df34c15c3a1dd3336c/frontend/src/app/organization/organization.service.ts#L23-L25):

<table>
 <tr><th width="520">Signals in Services</th></tr>
<tr>
<td>
 
```ts
export class OrganizationService {
  /** Organizations signal */
  private organizationsSignal: WritableSignal<Organization[]> = signal([]);
  organizations = this.organizationsSignal.asReadonly();

  // ...
}
```
</td>
</tr>
</table>

The `organizationsSignal` signal is writable and is scoped only to the service. The public `organizations` signal is read only.

## Computed Signals

Angular provides a very nice way for us to create signals that return a result based on the value of another signal, enabling us to create a signal whose result is a mutation of another signal. In the past with observables, we would need to model this behavior using pipes or filters, which often became tedious or confusing since observable values are accessible only from closures within subscriptions. These computed signals can be created with the `computed(() => {})` wrapper.

For example, if we wanted to access a list of organizations that we are only the admin of, we can create a computed signal:

<table>
 <tr><th width="520">`OrganizationAdminComponent` - TS</th><th width="520">`OrganizationAdminComponent` - HTML</th></tr>
<tr>
<td>
 
```ts
@Component(...)
class OrganizationAdminComponent {

  // Store the list of organizations
  organizations: WritableSignal<Organization[]> = signal([]);
  
  // Find admin organizations
  adminOrganizations = computed(() => {
    return this.organizations().filter((organization) => {
      return this.organizationService.isAdmin(organization);
    });
  });

  // ... (many items omitted)
}
```

</td>
 <td>
  
```html
<div>
  <organization-card
    *ngFor="let organization
      of adminOrganizations()"
    [organization]="organization"
  />
</div>
```

</td>
</tr>
</table>

This is amazing as it reduces boilerplate code with creating a separate pipe, and it is more readable overall.

You may be wondering about the efficiency of computed signals, especially considering this rather expensive filtering operation. However, computed signals are both ***lazily evaluated*** and ***memoized***, meaning that computed signals are not calculated until the first time their value is read. Then, that value is cached. Every time the computed signal is accessed again, the cached value is returned without recalculating. If the original signal (in this case `organizations()`) that the computed signal relies on is changed, then Angular knows the computed signal's cached value is no longer valid and will re-calculate its value the next time it is called.

## Angular Effects

Sometimes, we also want actions to occur whenever the value of a signal changes. Imagine that we had a filter button to filter organizations, and we wanted the list of organizations to change based on the filter we apply. We can store the current search bar query as a signal:

<table>
 <tr><th width="520">Reactive Searching</th></tr>
<tr>
<td>
 
```ts
organizations: WritableSignal<Organization[]> = signal([]);
filter: WritableSignal<string> = signal("");

// ...

updateOrganizations(filter: string) {
  this.http.get<Organization[]>('/api/organizations/' + filter)
    .subscribe((organizations) => {
      this.organizations.set(organizations);
    });
}
```

</td>
</tr>
</table>

What if we want to call `updateOrganizations()` every time our filter button changed? We can create an **effect**. Effects are called every time the value of a signal called within them changes. For example:

<table>
 <tr><th width="520">Reactive Searching</th></tr>
<tr>
<td>
 
```ts
organizations: WritableSignal<Organization[]> = signal([]);
filter: WritableSignal<string> = signal("");

// Effect:
filterEffect = effect(() => {
  updateOrganizations(filter());
})
```

</td>
</tr>
</table>

In the effect above, we call `filter()`, which is a signal from above. This creates the connection between the effect's action and the signal. So, whenever the signal's value changes, the effect's body is called.

This is also extremely useful paired with pagination, which will be discussed Later.

## Conclusion

With the introduction of Angular Signals, ***`RxObject` has been deprecated***! Signals are now the preferred way to work with reactive objects in our code. In the refactor, `RxObject` has been largely removed and replaced with signals where applicable. For good examples of the usage of signals, computed signals, and effects, I recommend checking out the newly refactored **Events** and **Organizations** features.

# HTML Syntax Changes <a name="ch2"></a>

The latest Angular versions have also made a large change to how HTML operations are performed. Currently, Angular uses built-in *directives* such as `*ngIf` and `*ngFor` in HTML elements to render HTML based on the values from the component TypeScript file.

Under the hood, Angular has improved and refined its hydration system, which is the way it handles rendering HTML based on the state of values in TypeScript. To take advantage of these new features, Angular has added new HTML features that move away from using built-in directives in favor of a more declarative syntax found in many other frontend frameworks such as React.

Compare the old *if-statement* to the new one:

<table>
 <tr><th width="520">Old If-Else Construction</th><th width="520">New If-Else Construction</th></tr>
<tr>
<td>
 
```html
<p *ngIf="condition(); else elseBlock">True here.</p>
<ng-template #elseBlock>
  <p>False here.</p>
</ng-template>
```

</td>
 <td>
  
```html
@if (condition()) {
  <p>True here.</p>
} @else {
  <p>False here.</p>
}
```

</td>
</tr>
</table>

This new construction is great. Not only is it more readable, but the `@else` block can be created without using an extraneous `<ng-template>` object like we had to use in the past. Most of the `*ngIf` statements in the CSXL site have been rewritten to use this new convention.

In addition, for-loops have changed as well to include more modern syntax. Compare the following, drawing on the organization example used in the previous section:

<table>
 <tr><th width="520">Old Loop Construction</th><th width="520">New Loop Construction</th></tr>
<tr>
<td>
 
```html
<organization-card
  *ngFor="let organization of organizations()"
  [organization]="organization"
/>
```

</td>
 <td>
  
```html
@for (organization of organizations(); track organization.id) {
  <organization-card> [organization]="organization" />
}
```

</td>
</tr>
</table>

The new for-loop convention is more readable, as it is clear to see what objects are repeating. In addition, it is no longer required to have an extraneous `<div>` if you want to include multiple elements within the loop body.

You likely noticed the new `track` statement in the `@for` loop. The new Angular loop requires the addition of an identifier to be tracked for every iteration. Every HTML element within the DOM generated by this for loop will have an identifier attached to it. This unique identifier is used by Angular's hydration system to identify elements, enabling the updating of only certain elements without having to refresh all of the elements in the DOM tree. This enables the UI refreshing to be significantly more efficient. This identification system is used by many frontend tools across full-stack development, including in loops in iOS's SwiftUI framework and Android's Jetpack Compose system. Learn more about the `track` statement in the official documentation [here](https://v17.angular.io/api/core/for#-track-and-objects-identity-).