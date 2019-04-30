# Understanding WordPress Files
WordPress has a few files to be aware of to get started with creating a theme. Usually you only modify the files INSIDE the `wp-content` folder. The folder we'll mainly be modifying would be inside the `theme` folder. If you're creating a plugin (and have the time to create one), you would be using the plugins folder. Anyways, for now just use the themes. When navigating to the themes folder, you'll see WordPress has given you a few default folders - such as, twentysixteen or twentyseventeen. You can refer to this site for documentation: [https://developer.wordpress.org/themes/](https://developer.wordpress.org/themes/).    

***
## Creating a child-theme
Since there already is a parent theme and you have installed it (which was called `Minamaze`). A child theme's basic and required files are the `function.php` and the `style.css`. In these files you are required to have this line of code in the `function.php` to ensure, the parent's theme styles are included and implemented to the child.
```php 
 /**
   * This allows the child theme to be initialized as well as loop through all the parent theme's css files
   * to properly add the child theme style
   */
  function my_theme_enqueue_styles() : void {

      $parent_style = 'minamaze-style'; // This is the parent theme.

      wp_enqueue_style( $parent_style, get_template_directory_uri() . '/style.css' ); //This is necessary to have the parents css included
      wp_enqueue_style( 'child-style',
          get_stylesheet_directory_uri() . '/style.css',
          array( $parent_style ),
          wp_get_theme()->get('Version')
      );
  }
  add_action( 'wp_enqueue_scripts', 'my_theme_enqueue_styles' );
```

And in the `style.css`, you'll require the comments at the very top of the stylesheet (THIS IS MANDATORY OR ELSE YOU'LL BE UNABLE TO LOAD THE THEME PROPERLY).

```css
/*
Theme Name: SJSU Art Gallery Minamaze Child
Theme URI: http://www.thinkupthemes.com/free/minamaze-free/
Author: ThinkUpThemes
Author URI: http://www.ThinkUpThemes.com
Description: Minamaze the free version of the multi-purpose professional theme (Minamaze Pro) ideal for a business or blog website. The theme has a responsive layout, HD retina ready and comes with a powerful theme options panel with can be used to make awesome changes without touching any code. The theme also comes with a full width easy to use slider. Easily add a logo to your site and create a beautiful homepage using the built-in homepage layout.
Template: minamaze
*/
```

### Theme Customization for the User
[Theme Customization API](https://codex.wordpress.org/Theme_Customization_API)
[Developer Customize API ](https://developer.wordpress.org/themes/customize-api/)

