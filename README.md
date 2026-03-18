# ACF Snippets for Zed

177 curated ACF code snippets for [Zed](https://zed.dev).
Not static text dumps — these are **smart snippets** that use Zed's modern snippet engine to its full potential.

**Author:** [Renzo Johnson](https://renzojohnson.com)

## Why This Extension Is Different

### Choice Dropdowns

Select from valid options instead of guessing parameter values:

```
'return_format' => '${1|array,url,id|}'
```

Tab to a choice placeholder and pick from a dropdown — 34 snippets use this for field types, return formats, layouts, operators, and more.

### Linked Placeholders

Type once, update everywhere. In `acf:row:loop`, the field name you type in the `if` statement automatically appears in the `while`:

```php
if (have_rows('my_repeater')) :
    while (have_rows('my_repeater')) : the_row();
```

### Smart Defaults

Every snippet ships with sensible defaults based on real-world ACF usage — not empty strings. Priority 20 for save_post (after save), `'option'` for options page access, `'table'` layout for repeaters.

### Modern ACF Coverage

Full coverage of the modern ACF API including ACF Blocks (block.json + legacy), REST API integration, Local JSON management, front-end forms, bidirectional relationships, and WooCommerce integration.

## Install

**Option A — Extensions Gallery**
1. Open Zed
2. `Cmd+Shift+P` → "zed: extensions"
3. Search "ACF Snippets"
4. Click Install

**Option B — Command Palette**
1. `Cmd+Shift+P` → "zed: install extension"
2. Enter `acf-snippets`

## Usage

Type `acf:` in any `.php` file and browse all 176 PHP snippets.
For block.json scaffolding, type `acf:block:json` in any `.json` file.

## Snippet Reference

### Get Fields (12)

| Prefix | Description |
|--------|-------------|
| `acf:get:field` | Get field value from current or specific post |
| `acf:get:field_object` | Get field object with all settings |
| `acf:get:field_objects` | Get all field objects for a post |
| `acf:get:fields` | Get all field values as associative array |
| `acf:get:sub_field` | Get sub field value (inside have_rows loop) |
| `acf:get:sub_field_object` | Get sub field object with all settings |
| `acf:get:from_post` | Get field from a specific post ID |
| `acf:get:from_user` | Get field from a user profile |
| `acf:get:from_term` | Get field from a taxonomy term |
| `acf:get:from_option` | Get field from an options page |
| `acf:get:unformatted` | Get raw/unformatted field value |
| `acf:get:escaped` | Get HTML-escaped field value (ACF 6.2.6+) |

### Display Fields (5)

| Prefix | Description |
|--------|-------------|
| `acf:the:field` | Display (echo) field value |
| `acf:the:sub_field` | Display sub field value inside loop |
| `acf:the:option` | Display field from options page |
| `acf:the:escaped` | Display HTML-escaped field value |
| `acf:the:fallback` | Display field with fallback if empty |

### Update Fields (9)

| Prefix | Description |
|--------|-------------|
| `acf:update:field` | Update field value |
| `acf:update:post` | Update field on specific post |
| `acf:update:user` | Update field on user profile |
| `acf:update:term` | Update field on taxonomy term |
| `acf:update:option` | Update field on options page |
| `acf:update:repeater` | Update entire repeater data |
| `acf:update:flex` | Update flexible content data |
| `acf:update:checkbox` | Update checkbox/select array |
| `acf:update:sub_field` | Update sub field within row |

### Delete Fields (4)

| Prefix | Description |
|--------|-------------|
| `acf:delete:field` | Delete field value |
| `acf:delete:user` | Delete field from user profile |
| `acf:delete:option` | Delete field from options page |
| `acf:delete:sub_field` | Delete sub field value |

### Row Operations (8)

| Prefix | Description |
|--------|-------------|
| `acf:row:loop` | Basic repeater loop with have_rows |
| `acf:row:nested` | Nested repeater loop (parent + child) |
| `acf:row:flex` | Flexible content loop with layout checks |
| `acf:row:add` | Add a new row to a repeater |
| `acf:row:update` | Update a specific row |
| `acf:row:delete` | Delete a specific row |
| `acf:row:reset` | Reset rows after early break |
| `acf:row:index` | Get current row index |

### Field Group Registration (8)

| Prefix | Description |
|--------|-------------|
| `acf:register:group` | Register complete field group with all settings |
| `acf:register:group_post` | Field group for post type |
| `acf:register:group_page` | Field group for page template |
| `acf:register:group_options` | Field group for options page |
| `acf:register:group_taxonomy` | Field group for taxonomy |
| `acf:register:group_user` | Field group for user form |
| `acf:register:field` | Add individual field to group |
| `acf:register:remove` | Remove a field group |

### Field Types (33)

| Prefix | Description |
|--------|-------------|
| `acf:field:text` | Text field |
| `acf:field:textarea` | Textarea field |
| `acf:field:number` | Number field |
| `acf:field:range` | Range slider field |
| `acf:field:email` | Email field |
| `acf:field:url` | URL field |
| `acf:field:password` | Password field |
| `acf:field:image` | Image field |
| `acf:field:file` | File field |
| `acf:field:wysiwyg` | WYSIWYG editor field |
| `acf:field:oembed` | oEmbed field |
| `acf:field:gallery` | Gallery field |
| `acf:field:select` | Select dropdown field |
| `acf:field:checkbox` | Checkbox field |
| `acf:field:radio` | Radio button field |
| `acf:field:button_group` | Button group field |
| `acf:field:true_false` | True/False toggle field |
| `acf:field:link` | Link field |
| `acf:field:post_object` | Post Object field |
| `acf:field:page_link` | Page Link field |
| `acf:field:relationship` | Relationship field |
| `acf:field:taxonomy` | Taxonomy field |
| `acf:field:user` | User field |
| `acf:field:google_map` | Google Map field |
| `acf:field:date_picker` | Date Picker field |
| `acf:field:date_time_picker` | Date Time Picker field |
| `acf:field:time_picker` | Time Picker field |
| `acf:field:color_picker` | Color Picker field |
| `acf:field:repeater` | Repeater field (PRO) |
| `acf:field:flexible_content` | Flexible Content field (PRO) |
| `acf:field:group` | Group field |
| `acf:field:clone` | Clone field |
| `acf:field:tab` | Tab layout field |

### Blocks (9)

| Prefix | Description |
|--------|-------------|
| `acf:block:json` | block.json scaffold (JSON scope) |
| `acf:block:register` | Register block from block.json |
| `acf:block:template` | Render template with all variables |
| `acf:block:callback` | Render callback function |
| `acf:block:legacy` | acf_register_block_type (legacy) |
| `acf:block:inner` | InnerBlocks support |
| `acf:block:preview` | Block with example/preview data |
| `acf:block:styles` | Block style variations |
| `acf:block:context` | Block context passing |

### Options Pages (6)

| Prefix | Description |
|--------|-------------|
| `acf:options:page` | Create options page |
| `acf:options:sub_page` | Create options sub-page |
| `acf:options:get` | Get field from options page |
| `acf:options:multiple` | Multiple sub-pages scaffold |
| `acf:options:icon` | Options page with custom icon |
| `acf:options:rest` | Options page with REST API |

### Front-end Forms (5)

| Prefix | Description |
|--------|-------------|
| `acf:form:display` | Display front-end form |
| `acf:form:new_post` | Form to create new post |
| `acf:form:edit` | Form to edit existing post |
| `acf:form:register` | Register reusable form |
| `acf:form:head` | Form head + template setup |

### Action Hooks (12)

| Prefix | Description |
|--------|-------------|
| `acf:action:init` | ACF init hook |
| `acf:action:save_post` | After save (priority 20) |
| `acf:action:save_post_before` | Before save (priority 5) |
| `acf:action:render_field` | Render field HTML |
| `acf:action:render_field_settings` | Render field settings |
| `acf:action:input_enqueue` | Enqueue scripts on ACF pages |
| `acf:action:input_head` | Admin head on ACF pages |
| `acf:action:input_footer` | Admin footer on ACF pages |
| `acf:action:input_form_data` | After form hidden inputs |
| `acf:action:field_group_enqueue` | Enqueue on field group pages |
| `acf:action:validate_save` | Validate save post |
| `acf:action:options_save` | Options page save |

### Filter Hooks — Values (15)

| Prefix | Description |
|--------|-------------|
| `acf:filter:load_value` | Filter loaded value |
| `acf:filter:load_value_type` | Filter by field type |
| `acf:filter:load_value_name` | Filter by field name |
| `acf:filter:update_value` | Filter before save |
| `acf:filter:update_value_type` | Filter update by type |
| `acf:filter:format_value` | Filter formatted value |
| `acf:filter:format_value_type` | Filter format by type |
| `acf:filter:validate_value` | Custom validation |
| `acf:filter:validate_value_name` | Validate specific field |
| `acf:filter:load_field` | Modify field settings |
| `acf:filter:load_field_name` | Modify specific field |
| `acf:filter:prepare_field` | Modify before render |
| `acf:filter:update_field` | Modify field before DB save |
| `acf:filter:pre_save_post` | Modify post before form save |
| `acf:filter:upload_prefilter` | Validate file before upload |

### Filter Hooks — Queries (10)

| Prefix | Description |
|--------|-------------|
| `acf:query:post_object` | Filter post object query |
| `acf:query:post_object_result` | Filter post object display |
| `acf:query:relationship` | Filter relationship query |
| `acf:query:relationship_result` | Filter relationship display |
| `acf:query:taxonomy` | Filter taxonomy query |
| `acf:query:taxonomy_result` | Filter taxonomy display |
| `acf:query:user` | Filter user query |
| `acf:query:user_result` | Filter user display |
| `acf:query:google_map_api` | Set Google Maps API key |
| `acf:query:wysiwyg_toolbars` | Custom WYSIWYG toolbar |

### Filter Hooks — Settings (8)

| Prefix | Description |
|--------|-------------|
| `acf:settings:hide_admin` | Hide ACF admin menu |
| `acf:settings:save_json` | Set JSON save point |
| `acf:settings:load_json` | Add JSON load points |
| `acf:settings:disable_rest` | Disable REST API |
| `acf:settings:rest_format` | Set REST API format |
| `acf:settings:options_ui` | Enable options pages UI |
| `acf:settings:post_types` | Enable custom post types UI |
| `acf:settings:block_args` | Filter block registration args |

### Local JSON (4)

| Prefix | Description |
|--------|-------------|
| `acf:json:save` | Custom JSON save point |
| `acf:json:load` | Multiple JSON load points |
| `acf:json:filename` | Custom JSON filename |
| `acf:json:save_by_type` | Save by type (ACF 6.2+) |

### REST API (6)

| Prefix | Description |
|--------|-------------|
| `acf:rest:enable` | Enable field group in REST |
| `acf:rest:format_value` | Format value for REST |
| `acf:rest:filter_fields` | Filter visible REST fields |
| `acf:rest:schema` | Custom field schema |
| `acf:rest:links` | Control embed links |
| `acf:rest:disable` | Disable REST entirely |

### Common Patterns (14)

| Prefix | Description |
|--------|-------------|
| `acf:pattern:group` | Display group field |
| `acf:pattern:gallery` | Display gallery images |
| `acf:pattern:google_map` | Display Google Map data |
| `acf:pattern:image` | Display image field |
| `acf:pattern:file` | Display file download link |
| `acf:pattern:link` | Display link field |
| `acf:pattern:relationship` | Display relationship posts |
| `acf:pattern:taxonomy` | Display taxonomy terms |
| `acf:pattern:post_object` | Display post object |
| `acf:pattern:color` | Display color as style |
| `acf:pattern:query_meta` | WP_Query by ACF meta |
| `acf:pattern:order_by_meta` | Order posts by ACF field |
| `acf:pattern:bidirectional` | Legacy bidirectional relationship |
| `acf:pattern:dynamic_choices` | Populate select from posts |

### Conditionals (4)

| Prefix | Description |
|--------|-------------|
| `acf:if:field` | Check if field has value |
| `acf:if:rows` | Check if repeater has rows |
| `acf:if:equals` | Check field equals value |
| `acf:if:exists` | Check if ACF is active |

### WooCommerce Integration (5)

| Prefix | Description |
|--------|-------------|
| `acf:woo:product` | Get ACF field from product |
| `acf:woo:order` | Get ACF field from order |
| `acf:woo:category` | Get ACF field from product category |
| `acf:woo:single_product` | Display ACF on single product |
| `acf:woo:archive` | Display ACF on product archive |

## Prefix Convention

| Prefix | Category | Count |
|--------|----------|-------|
| `acf:get:` | Get Fields | 12 |
| `acf:the:` | Display Fields | 5 |
| `acf:update:` | Update Fields | 9 |
| `acf:delete:` | Delete Fields | 4 |
| `acf:row:` | Row Operations | 8 |
| `acf:register:` | Field Group Registration | 8 |
| `acf:field:` | Field Types | 33 |
| `acf:block:` | Blocks | 9 |
| `acf:options:` | Options Pages | 6 |
| `acf:form:` | Front-end Forms | 5 |
| `acf:action:` | Action Hooks | 12 |
| `acf:filter:` | Filter Hooks — Values | 15 |
| `acf:query:` | Filter Hooks — Queries | 10 |
| `acf:settings:` | Filter Hooks — Settings | 8 |
| `acf:json:` | Local JSON | 4 |
| `acf:rest:` | REST API | 6 |
| `acf:pattern:` | Common Patterns | 14 |
| `acf:if:` | Conditionals | 4 |
| `acf:woo:` | WooCommerce Integration | 5 |
| | **Total** | **177** |

## Requirements

- [Zed editor](https://zed.dev)

## License

MIT License. Copyright (c) 2026 [Renzo Johnson](https://renzojohnson.com).
