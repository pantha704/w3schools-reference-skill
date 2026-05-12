# W3Schools Reference Skill

Quick-reference skill for retrieving any W3Schools documentation, tutorials, or examples. Covers the full curriculum from HTML basics to advanced backend frameworks.

## URL Patterns

W3Schools uses consistent URL structures. All content is reachable via predictable paths.

### Base URLs
- **Tutorials**: `https://www.w3schools.com/{topic}/default.asp`
- **References**: `https://www.w3schools.com/{topic}/{topic}_ref.asp`
- **How To**: `https://www.w3schools.com/howto/howto_{slug}.asp`
- **Try It**: `https://www.w3schools.com/{topic}/tryit.asp?filename={id}`

### Core Topics (Frontend)
| Topic | Tutorial | Reference | Try It |
|-------|----------|-----------|--------|
| HTML | `/html/default.asp` | `/tags/default.asp` | `/html/tryit.asp?filename=...` |
| CSS | `/css/default.asp` | `/cssref/default.asp` | `/css/tryit.asp?filename=...` |
| JavaScript | `/js/default.asp` | `/jsref/default.asp` | `/js/tryit.asp?filename=...` |
| React | `/react/default.asp` | — | `/react/tryit.asp?filename=...` |
| TypeScript | `/typescript/default.asp` | — | — |
| Vue | `/vue/default.asp` | — | — |
| Angular | `/angular/default.asp` | — | — |
| jQuery | `/jquery/default.asp` | `/jquery/jquery_ref.asp` | — |
| Bootstrap 5 | `/bootstrap5/default.asp` | — | — |
| Tailwind | `/tailwind/default.asp` | — | — |
| Sass | `/sass/default.asp` | `/sass/sass_functions_string.php` | — |
| SVG | `/svg/default.asp` | `/svg/svg_reference.asp` | — |
| Canvas | `/canvas/default.asp` | — | — |

### Styling & Design
| Topic | URL |
|-------|-----|
| CSS Colors | `/colors/default.asp` |
| CSS Icons | `/icons/default.asp` |
| CSS Graphics | `/graphics/default.asp` |
| RWD (Responsive) | `/css/css_rwd_intro.asp` |
| CSS Grid | `/css/css_grid.asp` |
| CSS Flexbox | `/css/css3_flexbox.asp` |
| CSS Animations | `/css/css3_animations.asp` |
| CSS Transitions | `/css/css3_transitions.asp` |
| CSS Transforms | `/css/css3_2dtransforms.asp` |
| CSS Variables | `/css/css3_variables.asp` |
| CSS Media Queries | `/css/css3_mediaqueries.asp` |
| CSS Filters | `/cssref/css3_pr_filter.asp` |

### Backend & Languages
| Topic | Tutorial | Reference |
|-------|----------|-----------|
| Python | `/python/default.asp` | `/python/python_reference.asp` |
| SQL | `/sql/default.asp` | `/sql/sql_ref.asp` |
| MySQL | `/mysql/default.asp` | — |
| PHP | `/php/default.asp` | `/php/php_ref.asp` |
| Node.js | `/nodejs/default.asp` | — |
| MongoDB | `/mongodb/default.asp` | — |
| PostgreSQL | `/postgresql/default.asp` | — |
| Django | `/django/default.asp` | — |
| Java | `/java/default.asp` | — |
| C | `/c/default.asp` | — |
| C++ | `/cpp/default.asp` | — |
| C# | `/cs/default.asp` | — |
| Go | `/go/default.asp` | — |
| Rust | `/rust/default.asp` | — |
| Kotlin | `/kotlin/default.asp` | — |
| Swift | `/swift/default.asp` | — |
| R | `/r/default.asp` | — |
| Bash | `/bash/default.asp` | — |
| Git | `/git/default.asp` | — |

### Web APIs & Browser
| Topic | URL |
|-------|-----|
| DOM | `/js/js_htmldom.asp` |
| Fetch API | `/js/js_api_fetch.asp` |
| Web Storage | `/html/html5_webstorage.asp` |
| Web Workers | `/html/html5_webworkers.asp` |
| Geolocation | `/html/html5_geolocation.asp` |
| Drag & Drop | `/html/html5_draganddrop.asp` |
| Canvas API | `/canvas/default.asp` |
| WebGL | `/graphics/webgl_intro.asp` |

### Data & Analytics
| Topic | URL |
|-------|-----|
| NumPy | `/numpy/default.asp` |
| Pandas | `/pandas/default.asp` |
| SciPy | `/scipy/default.asp` |
| Matplotlib | `/matplotlib/default.asp` |
| Machine Learning | `/python/python_ml_getting_started.asp` |
| Data Science | `/datascience/default.asp` |
| Excel | `/excel/default.asp` |
| Google Sheets | `/googlesheets/default.asp` |
| Statistics | `/statistics/default.asp` |

### How To Guides
- Base: `https://www.w3schools.com/howto/howto_{slug}.asp`
- Examples:
  - Parallax: `/howto/howto_css_parallax.asp`
  - Sticky Navbar: `/howto/howto_js_navbar_sticky.asp`
  - Modal: `/howto/howto_css_modals.asp`
  - Sidebar: `/howto/howto_js_sidenav.asp`
  - Tabs: `/howto/howto_js_tabs.asp`
  - Accordion: `/howto/howto_js_accordion.asp`
  - Slideshow: `/howto/howto_js_slideshow.asp`
  - Dropdown: `/howto/howto_js_dropdown.asp`
  - Tooltip: `/howto/howto_css_tooltip.asp`
  - Loader: `/howto/howto_css_loader.asp`

### Exercises & Quizzes
- HTML: `/html/html_exercises.asp`
- CSS: `/css/css_exercises.asp`
- JavaScript: `/js/js_exercises.asp`
- Python: `/python/python_exercises.asp`
- SQL: `/sql/sql_exercises.asp`
- PHP: `/php/php_exercises.asp`
- Bootstrap: `/bootstrap/bootstrap_exercises.asp`
- jQuery: `/jquery/jquery_exercises.asp`

## Usage Patterns

### Find a Specific Topic
Construct URL: `https://www.w3schools.com/{category}/{topic}_{subtopic}.asp`

Examples:
- CSS Flexbox: `https://www.w3schools.com/css/css3_flexbox.asp`
- JS Array Methods: `https://www.w3schools.com/js/js_array_methods.asp`
- HTML Forms: `https://www.w3schools.com/html/html_forms.asp`

### Search W3Schools
Use site-specific Google search:
```
site:w3schools.com CSS grid template areas
```

Or use their search: `https://www.w3schools.com/search/search.asp?q={query}`

### Reference Lookup
For property/attribute reference:
- CSS property: `/cssref/pr_{property}.asp`
  - Example: `/cssref/pr_background-color.asp`
- HTML attribute: `/tags/att_{tag}_{attr}.asp`
  - Example: `/tags/att_a_href.asp`
- JS method: `/jsref/{object}_{method}.asp`
  - Example: `/jsref/jsref_push.asp`

## Best Practices

1. **Start with tutorials** for learning new topics (`/topic/default.asp`)
2. **Use references** for quick lookups (`/topic/topic_ref.asp`)
3. **Try It editor** for testing code without setup
4. **How To guides** for common UI patterns
5. **Exercises** for practice and retention

## Quick Commands

```bash
# Read a tutorial
/webfetch https://www.w3schools.com/css/css3_flexbox.asp

# Read a reference
/webfetch https://www.w3schools.com/cssref/css3_pr_background-size.asp

# Read a How To
/webfetch https://www.w3schools.com/howto/howto_css_parallax.asp

# Read a specific property
/webfetch https://www.w3schools.com/cssref/pr_background-color.asp
```
