## Mockups
### Main page
![](https://user-images.githubusercontent.com/7848847/41226238-93eeed1e-6d79-11e8-88fa-c24dc93cef26.png)

### Object page
![](https://pp.userapi.com/c831108/v831108267/12aa58/zPLPn589FkQ.jpg)

### Finance page
![](https://pp.userapi.com/c848416/v848416472/3cab/LsKFiDMLE_s.jpg)

### Profile page
_comming soon..._

## Grid
### Base grid
![](https://pp.userapi.com/c846416/v846416915/7270e/c6yinsKJtSc.jpg)
All sizes must be multiples of base grid step. Including margins, paddings, icon sizes, etc. No one element can not be smaller then one grid cell. Exceptions are allowed, but must be well-grounded and its number should be minimal.
- `$grid-step: 8px`
### Column system
There are two types of grid:
- **Float grid.**
  Behaves like the Bootstraps `.container-float`. Includes 12 columns whose width are equal and depends on container width.
- **Static grid.**
  Columns width are equal and static
  Number of columns depends on container width. Columns width is static.
  ![](https://user-images.githubusercontent.com/7848847/43666632-4f964fd0-977d-11e8-8c7e-3bf11c7a4bc4.png)
### Typography
All text height and line height must be multiples of grid step.

In the future, it may be necessary to make the third type of grid whose width depends on screen width, adding offsets on left and right side (like Bootstraps `.container`)

[https://pastebin.com/fBXCenuf](Grid generator script)
