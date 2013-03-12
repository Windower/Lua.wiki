These interface functions allow for the display and manipulation of images.


### prim_create(prim_name)
* prim_name[string] - name of the primitive to create.  Try to choose something unique.

### prim_delete(prim_name)
* prim_name[string] - name of the primitive to delete.

### prim_set_color(prim_name, a, r, g, b)
* prim_name[string] - name of the primitive to operate on
* a[integer] - Alpha
* r[integer] - Red
* g[integer] - Green
* b[integer] - Blue

### prim_set_fit_to_texture(prim_name, fit)
* prim_name[string] - name of the primitive to operate on
* fit[boolean] - FitToTexture

### prim_set_position(prim_name, x_pos, y_pos)
* prim_name[string] - name of the primitive to operate on
* x_pos[number] - X position
* y_pos[number] - Y position

### prim_set_size(prim_name, x, y)
* prim_name[string] - name of the primitive to operate on
* x[number] - X size
* y[number] - Y size

### prim_set_texture(prim_name, texture)
* prim_name[string] - name of the primitive to operate on
* texture[string] - texture to set.  This path is relative to your addon directory.

### prim_set_repeat(prim_name, x_repeat, y_repeat)
* prim_name[string] - name of the primitive to operate on
* x_repeat[number] - X repetition value
* y_repeat[number] - Y repetition value

### prim_set_visibility(prim_name, visible)
* prim_name[string] - name of the primitive to operate on
* visible[boolean] - Visibility


[[Back to other output functions|Interface Functions : Output]]