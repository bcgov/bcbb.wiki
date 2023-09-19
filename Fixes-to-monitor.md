Items on this page are things that needed to be fixed in order to work as expected on BC MFIN Drupal projects. These should be monitored because an upstream fix may one day fix the issue. If contributed code is fixed:

1. test the contributed fix
2. if it passes, remove the custom fix
3. test again
4. if it passes, done

## Role delegation

The [role_delegation](https://www.drupal.org/project/role_delegation) was causing automated tests to fail.

The issue [was reported to the project maintainer](https://www.drupal.org/project/role_delegation/issues/3354012)

### Custom fix

Liam, please describe how you fixed it here