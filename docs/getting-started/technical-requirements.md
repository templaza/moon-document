---
sidebar_position: 2
---

# Technical Requirement
## Requirements:
- Moodle: 4.3 or later, 5.x
- PHP: 8.1 – 8.3 (Moodle 5.x needs PHP 8.2 or later)
- Database: one supported by your Moodle version (MySQL 8.0+, MariaDB 10.11+ or PostgreSQL)

## PHP Specifications:
- max_execution_time = 300
- max_input_time = 300
- max_input_vars = 5000 (the theme settings and the Layout Builder send many fields at once)
- memory_limit = 512M
- post_max_size = 10M
- upload_max_filesize = 10M

## Browser Support
- Chrome 64+
- Firefox 58+
- Edge 14+
- Safari 10+