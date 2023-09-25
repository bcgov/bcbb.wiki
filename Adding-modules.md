## Adding modules

### Contrib modules

Add the desired module to [*composer.json*](https://github.com/bcgov/bcbb/blob/1.0.x/composer.json) in this repo. It is recommended to keep the module list in alphabetical order.

### Custom modules

Create custom modules in the [modules](https://github.com/bcgov/bcbb/tree/1.0.x/modules) directory in this repo then add them to `composer.json`.

#### Namespace for custom modules

Custom modules should be preceded with `bcbb_`, for example, `bcbb_my_module`.

### Adding patches

Add the patch [*composer.json*](https://github.com/bcgov/bcbb/blob/1.0.x/composer.json) in this repo.

## Deploying base-build modules to projects

Once a module has been added to `composer.json` in the base-build, run `composer update` from a projects root. This will bring in any changes to the base-build or base theme.

> **Resources**
>
> Drupal documentation: [Using Composer to Install Drupal and Manage Dependencies](https://www.drupal.org/docs/develop/using-composer/manage-dependencies)
