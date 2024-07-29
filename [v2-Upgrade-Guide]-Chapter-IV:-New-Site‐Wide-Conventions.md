This document discusses some of the new site-wide conventions that the codebase follows, both in the backend and frontend stack, since the summer upgrade.

## Overview Models and the Separation of Entities and Models

One of the largest changes in data modeling since the summer upgrade is the change in approach to creating Pydantic models. In the past, given some database table (which we can assume is named `table` here and is defined by `TableEntity`), we typically created two models - `Table` and `TableDetails`. the `Table` model would contain all of the non-relationship fields, and `TableDetails` would contain all of the fields, including relationships. The `TableDetails` model would contain the regular non-detail models for objects that it would be related to.

This produces a few problems. First, most fatally, are data leaks. We saw this on display with the launch of the initial TA Applications feature at the end of the Spring semester. This feature added a many-to-many relationship between applications and sections. Application data is sensitive, as it includes students' GPAs and more. The API endpoints for applications were protected, however since we used detail models, the `SectionDetails` model included a field for `ta-applications`. This produced two problems - first, the ***Section APIs exposed every single application for every user***. This was not abused in production and caught early-on, but this could have caused many problems! Second, this extra data dramatically increases the *size* of data transferred along HTTP, thus slowing down HTTP requests and causing the site to load pages and information slowly. In fact, we caught the `ta-applications` security issue because the sections page had become significantly slower. Once we checked the network tab, we saw all of the users' applications per every section sitting in the response body.

As the site continues to grow and more relationships between tables get established, the existing model was no longer feasible. In addition, the *point* of the abstraction between entities and Pydantic models is so that our entities *model the database*, and that Pydantic models model the *type of data that the frontend expects*. In the spirit of this, many of the new features have been designed with specialty models that send to the frontend *all of the data that the page needs - but only that information.* There is no reason to expose unnecessary information, and this also helps with frontend design, as there are less nested objects. We have begun a convention that calls these types of models **Overview Models** (rather than *detail* models).

Here is an example of one such model from the new News Articles / Welcome Page feature:

```py
class ArticleOverview(BaseModel):
    """Data for an article."""
    id: int
    slug: str
    state: ArticleState
    title: str
    image_url: str
    synopsis: str
    body: str
    published: datetime
    last_modified: datetime | None
    is_announcement: bool
    organization_id: int | None
    organization_slug: str | None
    organization_logo: str | None
    organization_name: str | None
    authors: list[PublicUser]
```

There are a few things to note here. Notice that if we were to use a `ArticleDetails` model, we would likely have an `Organization` object (complete with all fields, including HeelLife and Instagram links, short and long description, etc) as a field of `ArticleDetails`. Instead, the `ArticleOverview` model only includes the organization slug, logo, and name - all that is required for the article view (for routing and displaying the image and name of the attached organization). In addition, rather than having a list of `User` models with all user data including ID, PID, onyen, etc, this model just has a list of `PublicUser` for authors, which is an abbreviated model for `User`.

The GET APIs for articles simply use `ArticleOverview` instead of other models such as `Article` or `ArticleDetails` - in fact, there is no `ArticleDetails` model in the codebase at all. On the frontend, we now have all of the data we need, but nothing extraneous, for designing the article page.

This overview model convention was also debuted in the My Courses feature, which combined and merged a lot of data from the former Academics feature. I recommend checking out these models for a more in-depth example of the usage and interactions between Overview models!

In general, as well as in future iterations of COMP 423, the separation between the data schema of Entities compared to Pydantic models will be stressed. They both serve different purposes, and it is important to be aware of these design choices, especially as the CSXL application continues to scale in size.

## Pagination

Another major change in convention involves pagination. The new standard is that, **for any API endpoint that we expect to return >25-30 models, should be paginated**. Backend pagination still works the same as it always did. Endpoints for events and event registrations are paginated. In addition, the new APIs for rosters, office hours events, ticket history, etc are all paginated. Pagination is extremely important to prevent an overload of data being sent across HTTP, ensures that load times on the site remain fast, and are now preferred in-general on most large API routes.

### Frontend Pagination Abstraction

To make frontend pagination easier to work with on the frontend, I created the new `Paginator<T>` abstraction, introduced in #456. This is a refactor using Angular v17. We can combine the signals functionality with the abstracted paginator to make our code much more readable and performant. Since this new abstraction is relatively more in-depth and harder to explain with text, I recorded a video that explains this better. View here:

**[Frontend Abstraction Pagination Walkthrough](https://www.youtube.com/watch?v=jqlYoLbraYg)**

## Using Joined Loads for Querying with Joins in SQLAlchemy

Another optimization we have begun to employ in the backend is the use of the `joinedload` in SQLAlchemy. When querying entities, all relationship fields are lazily loaded. For example, if we load an `EventEntity` object, the `organization` field, which is of type `OrganizationEntity`, is not loaded until it is accessed. Accessing this data after the fact utilizes foreign keys and requires a lookup in the table. At a large scale, this can cause performance issues.

To speed this up, we can use the `joinedload` option for certain fields, which would cause the fields to load *eagerly* (at the time the query is run). This means that we do all of the loading up-front, saving time and increasing efficiency.

In our events and organizations example, we can use `joinedload` like so:

```py
events_query = (
  select(EventEntity)
    .where(EventEntity.date >= datetime.now())
    .options(
      joinedload(EventEntity.organization)
    )
)
event_entities = self._session.scalars(events_query).all() 
```

In this example, all objects in the `event_entities` list will have their `organization` field eagerly loaded.

## Indexing for Faster Queries

Another database optimization is to place indexes on certain columns in our table so that queries are faster. Recall from COMP 210 and COMP 550 the time complexity benefits of accessing data from an indexed hash map or set compared to a standard list. The idea is the same here - if objects are commonly retrieved based on some column value, placing an index on that column would make indexing more optimal.

Since indexing takes up time and space, this is not necessary for all fields - only the fields most commonly queried. For example, this is the `email` field of the `UserEntity`, which is indexed:

```py
email: Mapped[str] = mapped_column(
  String(32), unique=True, index=True, nullable=False, default=""
)
```

## Frontend Reactive Objects using Signals and Effects

Remember from Chapter I that `RxObject` is no longer used - we use Signals instead! If you need a refresher, check out the chapter [here](https://github.com/unc-csxl/csxl.unc.edu/wiki/%5Bv2-Upgrade-Guide%5D-Chapter-I:-Upgrade-to-Angular-v18#introduction-to-reactive-objects-using-angular-signals-).

