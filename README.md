# Elementor REST Meta Manager

Expose Elementor’s hidden meta fields in the WordPress REST API with complete control, security options, post-type selection, and a built-in admin inspector tool.

This plugin is ideal for:
- Headless WordPress architectures  
- AI automation systems  
- Elementor migration/build tooling  
- API-driven applications  
- Agencies & developers needing structured access to Elementor’s metadata

---

## 🚀 Features

### 🔍 Expose Elementor Meta Fields
Toggle visibility of fields such as:

- `_elementor_data`
- `_elementor_edit_mode`
- `_elementor_template_type`
- `_elementor_version`
- `_elementor_css`
- `_elementor_page_assets`
- `_elementor_controls_usage`

You can also add your own extra meta keys.

---

## ⚙️ Custom REST Endpoint

Retrieve all enabled Elementor meta for any post:

GET /wp-json/vtt-elementor/v1/meta/{post_id}


Returns clean JSON containing only the fields you enabled.

---

## 🛡 Secure Access Controls

Each field can be:
- **Public** (accessible without authentication)
- **Protected** (requires logged-in user with a chosen capability)

---

## 🖥 Elementor Meta Inspector (Admin Tool)

Tools → Elementor REST Meta

Inspect Elementor meta for any post ID:
- Pretty JSON output  
- Truncation for long meta fields  
- Direct link to "Edit Post"  
- Perfect for debugging & API validation  

---

## 🧰 Developer Filters

```php
vtt_elementor_rest_meta_default_fields
vtt_elementor_rest_meta_options
vtt_elementor_rest_meta_sanitized_options


Example:

add_filter('vtt_elementor_rest_meta_default_fields', function($fields) {
    $fields['_custom_flag'] = [
        'label' => 'Custom Flag',
        'description' => 'Custom Elementor extension field.',
        'type' => 'string',
        'enabled' => true,
        'public' => false,
    ];
    return $fields;
});

🛠 Installation

Upload plugin files to /wp-content/plugins/elementor-rest-meta-manager

Activate via WordPress admin

Open Settings → Elementor REST Meta

Toggle fields + post types

Use REST endpoint or admin inspector


📄 License

Licensed under GPL-2.0+, consistent with WordPress.org requirements.

👤 Author

Ahmed Deghidy – Virtual Team Technology
https://virtualteamtechnology.com/

⭐ Support the Project

Give the repository a ⭐ on GitHub if you find it useful!


