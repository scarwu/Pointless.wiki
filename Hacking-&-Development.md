## Requirement

* PHP 5.3+
* Supported Phar extension

## Clone Project & Setup

	git://github.com/scarwu/Pointless.git
	cd Pointless
	./setup.sh

## Set Environment

	alias poid="/path/to/Pointless/src/Pointless.php"

## Package PHP files

	cd /path/to/Pointless
 	./build.php

## Project files structure

	.
	├── bin                      - Pointless Phar file
	└── src                      - Pointless source
	    ├── Pointless.php        - Pointless execute shell
	    ├── Boot.php             - Bootstrap loader
	    ├── Command              - All Command's Implement
	    ├── Library              - Pointless default library
	    │   ├── Compress.php
	    │   ├── ExtensionLoader.php
	    │   ├── GeneralFunction.php
	    │   ├── HTMLGenerator.php
	    │   └── Resource.php
	    ├── Plugin               - Git sub modules
	    │   ├── Markdown
	    │   └── NanoCLI
	    └── Sample               - Under this folder's files will copy into user's blog
	        ├── Config.php       - Blog configs
	        ├── Extension        - Blog extension about sitemap, atom, and etc.
	        ├── Markdown         - MD files
	        └── Theme            - Blog themes
	            └── Classic      - Theme name
	                ├── Css      - CSS files
	                ├── Js       - Javascript files
	                ├── Script   - Convert recource and generte HTML files
	                └── Template - HTML template

## User blog files structure

	.
	├── Config.php - Blog configs
	├── Deploy     - Git repository, to deploy blog
	├── Extension  - Blog extension about sitemap, atom, and etc.
	├── Markdown   - MD files
	├── Public     - All HTML files
	├── Resource   - Under this folder's files will copy into public folder
	└── Theme      - Blog themes

## Last

[Pull request](https://github.com/scarwu/Pointless/pulls) and [Submit issue](https://github.com/scarwu/Pointless/issues?state=open).