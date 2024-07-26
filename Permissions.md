### Academics

| Action              | Resource                         | Permission                                          |
| ------------------- | -------------------------------- | --------------------------------------------------- |
| `academics.course.create` | `course/`                     | Create a course. |
| `academics.course.update` | `course/{id}`                     | Update a course.  |
| `academics.course.delete` | `course/{id}` | Delete a course.  |
| `academics.section.create` | `section/`                     | Create a section. |
| `academics.section.update` | `section/{id}`                     | Update a section.  |
| `academics.section.delete` | `section/{id}` | Delete a section.  |
| `academics.section_member.create` | `section/{id}`                     | Create a section member for a section. |
| `academics.term.create` | `term/`                     | Create a term. |
| `academics.term.update` | `term/{id}`                     | Update a term.  |
| `academics.term.delete` | `term/{id}` | Delete a term.  |

### Applications

| Action              | Resource                         | Permission                                          |
| ------------------- | -------------------------------- | --------------------------------------------------- |
| `applications.create` | `applications/{id}`                     | Create applications for any user. |
| `applications.update` | `applications/{id}`                     | Update applications for any user.  |
| `applications.delete` | `applications/{id}` | Delete applications for any user.  |

### Articles

| Action              | Resource                         | Permission                                          |
| ------------------- | -------------------------------- | --------------------------------------------------- |
| `article.create` | `article/`                     | Create articles for the news feature. |
| `article.update` | `article/`                     | Update articles for the news feature.  |
| `article.delete` | `article/` | Delete articles for the news feature.  |

### Coworking

| Action                           | Resource                                       | Permission                                                        |
| -------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------- |
| `coworking.operating_hours.create` | `coworking/operating_hours`                      | Add new operating hours to the XL                                 |
| `coworking.operating_hours.delete` | `coworking/operating_hours/{operating_hours.id}` | Delete operating hours from the XL                                |
| `coworking.reservation.read`       | `user/{user.id}`                                 | Read the reservations of a specific user                          |
| `coworking.reservation.manage`     | `user/{user.id}`                                 | Manage (create/update/delete) the reservations of a specific user |


### Events

| Action                     | Resource                       | Permission                                   |
| -------------------------- | ------------------------------ | -------------------------------------------- |
| `organization.events.create` | `organization/{organization_id}` | Create an event. |
| `organization.events.update` | `organization/{organization_id}` | Update an event.  |
| `organization.events.delete` | `organization/{organization_id}` | Delete an event.  |

### Hiring

| Action              | Resource                         | Permission                                          |
| ------------------- | -------------------------------- | --------------------------------------------------- |
| `hiring.admin` | `*`                     | Manage hiring assignments and levels. |

### Organizations

| Action              | Resource                         | Permission                                          |
| ------------------- | -------------------------------- | --------------------------------------------------- |
| `organization.create` | `organization`                     | Create an organization to be added to the database. |
| `organization.delete` | `organization`                     | Delete an existing organization from the database.  |
| `organization.update` | `organization/{organization_slug}` | Update information about an existing organization.  |

### Permissions

| Action              | Resource                         | Permission                                          |
| ------------------- | -------------------------------- | --------------------------------------------------- |
| `permission.grant` | `...`                     | Grant a permission action to a user. |
| `permission.revoke` | `...`                     | Revoke a permission action from a user.  |

### Roles

| Action              | Resource                         | Permission                                          |
| ------------------- | -------------------------------- | --------------------------------------------------- |
| `role.list` | `role/`                     | List all of the user roles. |
| `role.create` | `role/`                     | Create user roles. |
| `role.details` | `role/{id}` | Get the details for a given role. |
| `role.grant_permission` | `role/{id}` | Grant a permission to a role. |
| `role.revoke_permission` | `role/{id}` | Remove a permission to a role. |
| `role.add_member` | `role/{id}` | Add a member to a role.  |
| `remove_member` | `role/{id}` | Remove a member from a role. |

### Rooms

| Action              | Resource                         | Permission                                          |
| ------------------- | -------------------------------- | --------------------------------------------------- |
| `room.create` | `room/`                     | Create rooms. |
| `room.update` | `room/{id}`                     | Update rooms. |
| `room.delete` | `room/{id}` | Delete rooms. |

### Users

| Action              | Resource                         | Permission                                          |
| ------------------- | -------------------------------- | --------------------------------------------------- |
| `user.list` | `user/`                     | List the details of all users. |
| `user.create` | `user/`                     | Create new users. |
| `user.update` | `user/` | Update details of existing users. |
