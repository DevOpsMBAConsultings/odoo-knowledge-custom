# OCA Knowledge Modules - Baseline Documentation

This document describes the baseline functionality of the modules included in the OCA `knowledge` repository (`https://github.com/OCA/knowledge`), specifically for Odoo 18, which is the starting point for the Odoo 19 migration.

## Core Module

### `document_page`
The core module that provides the foundational functionality for the Knowledge application in Odoo.
- **Description**: Allows users to write internal web pages for documentation.
- **Features**: 
  - Creates a "Knowledge" menu.
  - Allows organizing pages into Categories (acting as templates/folders).
  - Supports history diffing for pages (if `html_diff` library is installed).

## Extension Modules

The repository contains several extension modules that add functionality to the core `document_page` module:

- **`document_knowledge`**: Integration module that likely bridges the `document_page` functionality with the standard Odoo Knowledge app or extends its search/view capabilities.
- **`document_page_access_group`**: Allows defining specific access groups to control who can view or edit certain document pages.
- **`document_page_access_group_user_role`**: Extends access groups by allowing control based on User Roles (useful for granular permissions).
- **`document_page_approval`**: Implements an approval workflow for document pages, requiring pages to be reviewed and approved before being published or considered final.
- **`document_page_group`**: Allows defining access groups directly on the documents themselves.
- **`document_page_partner`**: Allows linking document pages to specific partners (customers/vendors).
- **`document_page_project`**: Links document pages to Odoo Projects, making it easy to keep project documentation integrated.
- **`document_page_reference`**: Allows including references (links to other records) on document pages.
- **`document_page_tag`**: Adds the ability to assign tags or keywords to pages and search for them.
- **`document_url`**: Allows adding a URL as an attachment to records.
- **`attachment_preview`**: Adds preview capabilities for attachments using Viewer.js.
- **`attachment_zipped_download`**: Allows downloading multiple attachments as a single ZIP file.

## Languages and Localization

Currently, the modules contain various Spanish translations (`es`, `es_AR`, `es_MX`, etc.), but do not have a specific `es_PA.po` (Panama) translation file. One of the goals is to enable `es_PA` localization, ensuring the modules are fully translated for Spanish (Panama).

## Migration Goal (To Odoo 19 Community)

The goal is to maintain all existing functionality from these Odoo 18 modules while porting the code (Views, Python models, Security, and Manifests) to Odoo 19 Community. No functionality will be removed during the migration.
