## Mockups
### Objects page
![](https://user-images.githubusercontent.com/7848847/41226238-93eeed1e-6d79-11e8-88fa-c24dc93cef26.png)

### Profile page
_comming soon..._


## Grid
Source: `/styles/grid.scss`
### Base grid
All sizes must be multiples of base grid step. Including margins, paddings, icon sizes, etc. No one element can not be smaller then one grid cell. Exceptions are allowed, but must be well-grounded and its number should be minimal.
- `$grid-step: 8px`
### Column system
There are two types of grid:
- Float grid.
  Behaves like the Bootstraps `.container-float`. Includes 12 columns whose width depends on container width.
- Static grid.
  Number of columns depends on container width. Columns width is static.

In the future, it may be necessary to make the third type of grid whose width depends on screen width, adding offsets on left and right side (like Bootstraps `.container`)