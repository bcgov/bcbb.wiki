# icons

The base-build theme uses a custom implementation of bootstrap icons.

You can add icons using a class on an element. For example, `<span class="icon-bi-funnel-fill">filter link</span>`.

The classes use `display:inline-flex;` so they work best to elements within a container.

You can have icons appear before or after an element, with or without an underline on the text. To show an underline, use the class `focus-underline`.

There are a limited set of icons available. We only generate what we need. You can contribute icons to the base-build making then available to other projects.

## How it works

Icons are created by adding a new class that references the icon you want to use. A scss mixin looks after the rest.

Here's an example of an existing icon set:

```scss
.icon-bi-bookmark-plus {@include icon-bi($bi-bookmark-plus);}
.icon-bi-bookmark-plus-after {@include icon-bi($bi-bookmark-plus,true);}
```

In the first example, an argument references the icon we want to use, `$bi-bookmark-plus`. In the second example, we use an optional second argument that will show the icon after the text.

## How to create a new icon class

This assumes you have sass set up in your environment and can compile css.

1. edit the [*/scss/components/_icons.scss*](https://github.com/bcgov/bcbb-theme/blob/1.0.x/scss/components/_icons.scss) file.
2. go to the [bootstrap icons page](https://icons.getbootstrap.com/) and find the icon you want to add.
3. copy the class name for the icon (1)  
   ![copy the class name](./images/find-bootstrap-icon-class.png)
4. create your class, it's a good practice to name the class with the icon class included, for examp,e `.icon-bi-my-icon`
5. add the class you copied in step 3 as an argument, make sure to prefix with a `$`, this calls the appropriate variable from the [bootstrap icon variables file](https://github.com/bcgov/bcbb-theme/blob/1.0.x/assets/bootstrap-icons/bi.scss).
6. *Optional* add a `true` argument if you want to show the icon after the text.
7. save
8. compile scss

### Visual reference

![construct an icon class](./images/add-bootstrap-icon-class.png)
