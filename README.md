# Maintainic

Simple maintenance mode plugin for WordPress.

[![Latest release](https://img.shields.io/github/v/release/ernilambar/maintainic?label=release&color=blue)](https://github.com/ernilambar/maintainic/releases/latest)
[![CI status](https://img.shields.io/github/actions/workflow/status/ernilambar/maintainic/code-quality.yml?branch=main&label=CI)](https://github.com/ernilambar/maintainic/actions/workflows/code-quality.yml)
[![Minimum WordPress version](https://img.shields.io/badge/WordPress-6.6%2B-blue?logo=wordpress)](#requirements)
[![Required PHP version](https://img.shields.io/badge/PHP-8.0%2B-blue?logo=php)](#requirements)
[![License](https://img.shields.io/github/license/ernilambar/maintainic?label=license&color=blue)](LICENSE)

## Features

- Enable/disable maintenance mode with a single toggle
- Customize site title, headline, and description
- Set background image and colors
- Administrators bypass maintenance mode automatically
- Returns 503 Service Unavailable status code

## Requirements

- WordPress 6.6+
- PHP 8.0+

## Installation

1. Download the latest release zip from [GitHub Releases](https://github.com/ernilambar/maintainic/releases/latest/download/maintainic.zip)
2. Upload the plugin folder to `/wp-content/plugins/`
3. Activate the plugin
4. Go to **Settings > Maintainic** to configure

## Usage

Navigate to **Settings > Maintainic** and enable maintenance mode. Customize the headline, description, and appearance as needed. Visitors will see the maintenance page while you can still browse and edit the site as an administrator.

## License

[GPLv2 or later](https://www.gnu.org/licenses/old-licenses/gpl-2.0.txt)
