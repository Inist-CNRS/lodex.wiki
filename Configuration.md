## Instance configuration

An instance can be configured from the Lodex interface in the settings menu.
Lodex provides access to a configuration file in JSON format, which mainly allows you to adjust the appearance of Lodex, the menus, the theme colors, and the breadcrumb trail. 

- `front.breadcrumb`: The list of the items displayed in the breadcrumb trail. The last item is not displayed on root page of the site. By default the list is empty.
Each item contains:
    - label: An object to specify the breadcrumb item label in each language eg: { "fr": "Accueil", "en": "Home" }
    - url: the URL where to go
    - isExternal :  the URL is external to the current website (true or false, default is false)
```json
 {
     "label": {
         "en": "Data Istex",
         "fr": "Données Istex"
      },
      "url": "http://localhost:3000",
      "isExternal": false
 }
```

- `front.menu`: The list of item displayed in the site menu. The order of the item in the array is the order of item in the menu.
Each item contains:
    - label: An object to specify the menu label in each language eg: { "fr": "Accueil", "en": "Home" }
    - icon: The icon used in the menu, can be either a [fontAwesome](https://fontawesome.com/icons?d=gallery) icon name. Careful the name must be in camel case, so `fa-home` become `faHome`. Or a custom svg file added in the theme. Note that an icon loaded from a file will not change color on hover and active.
    - position: `left`, `right` or `advanced`, tell where to display the menu item on the menu. If `advanced` is selected, the item will be added in the advanced menu.
    - role: The role of the menu, cab be either:
        - `home`: allow to navigate to the home of the site
        - `resources`: Allow to navigate to the list of resources (`/graph`)
        - `graphs`: Open the list of graph sub menu
        - `search`: Open the search panel
        - `admin`: Navigate to the admin. (This will only appear when logged as an admin)
        - `sign-in`: Link to login to the site. (This will only appear if not logged)
        - `sign-out`: Link to logout from the site. (This will only appear if logged)
        - `custom`: Add a custom link. The url is given by the link key.
        - `link`: The link used when in `custom` role, will be ignored otherwise. 
        You can add external link as well as internal link. For internal link, simply point to the html file in the custom theme folder. For example to add an about page with a custom icon:

```json
{
    "label": {
        "en": "About",
        "fr": "A propos"
    },
    "icon": "/about.svg",
    "position": "left",
    "role": "custom",
    "link": "/about.html"
}
```

By default the menu is:

```json
[
      {
        "label": {
                "en": "Home",
                "fr": "Accueil"
        },
        "icon": "faHome",
        "position": "left",
        "role": "home"
      },
      {
        "label": {
                "en": "Resources",
                "fr": "Ressources"
        },
        "icon": "faList",
        "position": "left",
        "role": "resources"
      },
      {
        "label": {
                "en": "Graphs",
                "fr": "Graphiques"
        },
        "icon": "faChartArea",
        "position": "advanced",
        "role": "graphs"
      },
      {
        "label": {
                "en": "Search",
                "fr": "recherche"
        },
        "icon": "faSearch",
        "position": "right",
        "role": "search"
      },
      {
        "label": {
                "en": "Admin",
                "fr": "Admin"
        },
        "icon": "faCogs",
        "position": "advanced",
        "role": "admin"
      },
      {
        "label": {
                "en": "Sign in",
                "fr": "Connexion"
        },
        "icon": "faSignInAlt",
        "position": "advanced",
        "role": "sign-in"
      },
      {
        "label": {
                "en": "Sign out",
                "fr": "Déconnexion"
        },
        "icon": "faSignOutAlt",
        "position": "advanced",
        "role": "sign-out"
      }
]
```

## Technical documentation

Technical configuration is handled by [node-config](https://github.com/lorenwest/node-config) and is located
inside `./config`:

- `default.js`: contains the default configuration which other files may override
- `development-dist.js`: will be duplicated as `development.js` with `make install` and override the default config with values specific to the development environment.
- `production-dist.js`: will be duplicated as `production.js` with `make install` and override the default config with values specific to the production environment.
- `test-dist.js`: will be duplicated as `test.js` with `make install` and override the default config with values specific to the test environment.

The expected configuration contains:

- `port`: Number - The application port
- `mongo`: Object - How to connect to the mongo server
- `auth`: Object - Configuration of the authentication mechanims
  - `cookieSecret`: String - secret used to encrypt the JWT token inside the authentication cookie
  - `headerSecret`: String - secret used to encrypt the JWT token inside the authentication header
  - `expiresIn`: Number - expiration delay of the JWT token in milliseconds
- `buildFrontend`: Boolean - determines wether the API should build the frontend with webpack. Used to disable build on test environment.
