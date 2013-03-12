These output interface functions allow the creation and manipulation of text boxes.

### tb_create(tb_name)
* tb_name[string] - name of the text box to create.  Try to choose something unique.

### tb_delete(tb_name)
* tb_name[string] - name of the text box to delete.

### tb_set_bg_color(tb_name, a, r, g, b)
* tb_name[string] - name of the text box to operate on
* a[integer] - Alpha
* r[integer] - Red
* g[integer] - Green
* b[integer] - Blue

### tb_set_bg_visibility(visible)
* tb_name[string] - name of the text box to operate on
* visible[boolean] - visibility

### tb_set_bold(tb_name, bold)
* tb_name[string] - name of the text box to operate on
* bold[boolean] - boldness

### tb_set_color(tb_name, a, r, g, b)
* tb_name[string] - name of the text box to operate on
* a[integer] - Alpha
* r[integer] - Red
* g[integer] - Green
* b[integer] - Blue

### tb_set_font(tb_name, font_name, font_size)
* tb_name[string] - name of the text box to operate on
* font_name[string] - font to use
* font_size[integer] - font size

### tb_set_italic(tb_name, italic)
* tb_name[string] - name of the text box to operate on
* italic[boolean] - italics

### tb_set_location(tb_name, x_pos, y_pos)
* tb_name[string] - name of the text box to operate on
* x_pos[number] - X position
* y_pos[number] - Y position

### tb_set_right_justified(tb_name, right_justified)
* tb_name[string] - name of the text box to operate on
* right_justified[boolean] - right justification

### tb_set_text(tb_name, text)
* tb_name[string] - name of the text box to operate on
* text[string] - Text to set

### tb_set_visibility(tb_name, visible)
* tb_name[string] - name of the text box to operate on
* visible[boolean] - Visibility


[[Back to other output functions|Interface Functions : Output]]