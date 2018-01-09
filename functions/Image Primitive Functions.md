These interface functions allow for the display and manipulation of images.


### windower.prim.create(prim_name)
  * `prim_name` *string* - name of the primitive to create.  Try to choose something unique.

### windower.prim.delete(prim_name)
  * `prim_name` *string* - name of the primitive to delete.

### windower.prim.set\_color(prim_name, a, r, g, b)
  * `prim_name` *string* - name of the primitive to operate on
  * `a` *integer* - Alpha
  * `r` *integer* - Red
  * `g` *integer* - Green
  * `b` *integer* - Blue

### windower.prim.set\_fit\_to\_texture(prim_name, fit)
  * `prim_name` *string* - name of the primitive to operate on
  * `fit` *boolean* - FitToTexture

### windower.prim.set\_position(prim\_name, x\_pos, y_pos)
  * `prim_name` *string* - name of the primitive to operate on
  * `x_pos` *number* - X position
  * `y_pos` *number* - Y position

### windower.prim.set\_size(prim_name, x, y)
  * `prim_name` *string* - name of the primitive to operate on
  * `x` *number* - X size
  * `y` *number* - Y size

### windower.prim.set\_texture(prim_name, texture)
  * `prim_name` *string* - name of the primitive to operate on
  * `texture` *string* - texture to set.  This must be the absolute path to the file.

### windower.prim.set\_repeat(prim\_name, x\_repeat, y_repeat)
  * `prim_name` *string* - name of the primitive to operate on
  * `x_repeat` *number* - X repetition value
  * `y_repeat` *number* - Y repetition value

### windower.prim.set\_visibility(prim_name, visible)
  * `prim_name` *string* - name of the primitive to operate on
  * `visible` *boolean* - Visibility
