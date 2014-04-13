### Requirement

* Linux (Ubuntu, Debian, etc...)
* PHP 5.4+
  - Phar
  - Iconv

### Install

    sudo curl https://raw.github.com/scarwu/Pointless/master/script/install.sh | sh

### Initialize Home

    poi home init <path>

You can put your blog folder to anywhere.

### Config Blog

    poi config

### Add a New Post 

    poi add

There has two types of post, one is `Static Page`, another is `Blog Article`.

### Generating Blog

    poi gen

### Test Server

    poi server

This command will start built-in PHP server, and default host is `http://127.0.0.1:3000` or `http://localhost:3000`.

### Deploy Your Blog

    poi deploy

Deploy your blog files to hosting server. We have supported `Github Page` now.

### Self-update

    sudo poi update