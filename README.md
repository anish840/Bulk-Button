Bulk Button (App) – Shopify Theme Block

Shopify app block that allows merchants to add a customizable "Bulk Button" to their store. On product pages, the button can dynamically link to a recommended product via metafields; elsewhere, it uses a fallback URL.

Features

Dynamic Linking on Product Pages: If product.metafields.custom.product_recomm exists, the button automatically links to that product.

Fallback Link: On non-product pages or if no metafield exists, it uses the block’s link setting.

Customizable Appearance:

Button label

Button style (primary, secondary, link)

Width (auto or custom percentage)

Option to open in a new tab

Installation

Copy the bulk-button.liquid file into your theme’s Sections directory.

In your theme editor, add the Bulk Button (App) block to any section.

Configure settings in the Shopify theme editor.

Usage
Settings
| Setting           | Type     | Description                                  | Default                |
| ----------------- | -------- | -------------------------------------------- | ---------------------- |
| `label`           | Text     | Button text shown to users                   | `View recommendations` |
| `link`            | URL      | Fallback link for non-product pages          | —                      |
| `open_in_new_tab` | Checkbox | Open link in a new tab                       | `false`                |
| `style`           | Select   | Button style: `primary`, `secondary`, `link` | `primary`              |
| `width`           | Select   | Button width: `auto` or `custom`             | `auto`                 |
| `custom_width`    | Range    | Width percentage if `custom` selected        | `100`                  |

Example
          {%- if final_link != blank -%}
            <a
              href="{{ final_link }}"
              class="app-bulk-button app-bulk-button--{{ block.settings.style }}"
              {% if block.settings.open_in_new_tab %}target="_blank" rel="noopener"{% endif %}
              style="width: {% if block.settings.width == 'custom' %}{{ block.settings.custom_width }}%{% else %}auto{% endif %};"
            >
              {{ block.settings.label }}
            </a>
          {%- endif -%}

🖌️ Styling Options
The block includes pre-defined CSS classes. You can override these in your main stylesheet:

Primary: Designed for high-contrast CTAs (default: black/white).

Secondary: Designed for subtle actions (default: light gray).

Link: Stripped of background and borders to blend into text.

Note: For specific layout adjustments, target the .app-bulk-button class in your CSS.

📄 License
This project is licensed under the MIT License. Feel free to use, modify, and distribute it in your commercial Shopify projects.
