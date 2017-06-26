:construction: This page is under construction, some content may be unusable.

# Table of contents

- [Dependencies](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#dependencies)
- [Download](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#download)
    - [Install with Bower](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#install-with-bower)
        - [Step 1 : Install NodeJS](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#step-1--install-nodejs)
        - [Step 2 : Install NPM](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#step-2--install-npm)
        - [Step 3 : Install Bower](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#step-3--install-bower)
        - [Step 4 : Install Bootstrap Calendar](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#step-4--install-bootstrap-calendar)
        - [Step 5 : List files you need to include in your document](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#step-5--list-files-you-need-to-include-in-your-document)
    - [Install with Composer](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#install-with-composer)
- [Usage](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#usage)
    - [Step 1 : Include files in your document](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#step-1--include-files-in-your-document)
    - [Step 2 : Render the default calendar](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#step-2--render-the-default-calendar)
    - [Step 3 : Check if it works](https://github.com/Serhioromano/bootstrap-calendar/wiki/Getting-started#step-3--check-if-it-works)

![separator](https://img15.hostingpics.net/pics/112401separator2.png)

# Dependencies
:information_source: Bootstrap Calendar depends on several libraries. Please be sure to include them.

Library | Dependencies | Inclusion order
------------ | ------------- | -------------
[**jQuery**](https://jquery.com) | Bootstrap depends on jQuery and Bootstrap Calendar depends on Bootstrap | Include JQuery before Bootstrap and Bootstrap calendar
[**Bootstrap**](http://getbootstrap.com) | Bootstrap Calendar depends on Bootstrap |  Include Bootstrap before Bootstrap Calendar
[**Underscore**](http://underscorejs.org) | Bootstrap Calendar use Underscore to render its templates (year/month/week/day views) | Include Underscore before Bootstrap Calendar 
[**Moment**](https://momentjs.com) | Bootstrap Calendar use Moment to convert dates | Include Moment before Bootstrap Calendar
[**Bootstrap Calendar**](http://bootstrap-calendar.eivissapp.com) | The component itself | Include it before using it in JavaScript

![separator](https://img15.hostingpics.net/pics/112401separator2.png)

# Download

:information_source: You can set up an instance of the calendar in various way, each one appealing to a different skill level and use case. Read through to see what suits your particular needs.

:warning: commands are given for Ubuntu, they may not be appropriate for all Linux distributions. If one of them doesn't work, feel free to search with your favourite search engine how to do the described step with your own distribution.

![separator](https://img15.hostingpics.net/pics/626613separatorlevel2.png)

## Install with Bower
### Step 1 : Install NodeJS
e.G. for Ubuntu
```bash
sudo apt-get install nodejs
```

### Step 2 : Install NPM
e.G. for Ubuntu
```bash
sudo apt-get install npm
```

### Step 3 : Install Bower
e.G. for Ubuntu
```bash
sudo npm install -g bower
```

:information_source: if you encounter the error `/usr/bin/env: node: No such file or directory`, please, follow this link: [node: No such file or directory :link:](https://stackoverflow.com/questions/21491996/installing-bower-on-ubuntu).

### Step 4 : Install Bootstrap Calendar
e.G. for Ubuntu
```bash
cd /path/to/the/wanted/location
bower install bootstrap-calendar
```

### Step 5 : List files you need to include in your document
e.G. for Ubuntu
```bash
bower list --path
```

![separator](https://img15.hostingpics.net/pics/626613separatorlevel2.png)

## Install with Composer
:construction: 

![separator](https://img15.hostingpics.net/pics/112401separator2.png)

# Usage

## Step 1 : Include files in your document
e.G.
```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
        <!-- ******************************* -->
        <!-- ************ jQuery *********** -->
        <!-- ******************************* -->
        <script src="/path/to/libraries/jquery/dist/jquery.js"></script>

        <!-- ******************************* -->
        <!-- ********** Bootstrap ********** -->
        <!-- ******************************* -->
        <!-- ****** depends on jQuery ****** -->
        <!-- ******************************* -->
        <script src="/path/to/libraries/bootstrap/dist/js/bootstrap.js"></script>

        <!-- ******************************* -->
        <!-- ********* Underscore ********** -->
        <!-- ******************************* -->
        <script type="text/javascript" src="/path/to/libraries/underscore/underscore.js"></script>

        <!-- ******************************* -->
        <!-- *********** Moment ************ -->
        <!-- ******************************* -->
    	<script type="text/javascript" src="/path/to/libraries/moment/moment.js"></script>

        <!-- ******************************* -->
        <!-- ********** Calendar *********** -->
        <!-- ******************************* -->
        <!-- **** depends on Underscore **** -->
        <!-- ****** depends on Moment ****** -->
        <!-- ******************************* -->
        <link rel="stylesheet" href="/path/to/libraries/bootstrap-calendar/css/calendar.css">
    	<script type="text/javascript" src="/path/to/libraries/bootstrap-calendar/js/calendar.js"></script>
</head>
[...]
```

## Step 2 : Render the default calendar
e.G.
```html
<body>
    <div id="calendar"></div>

    <script type="text/javascript">
        var calendar = $('#calendar').calendar({
            events_source: [
                {
                    "id": 1,
                    "title": "Event 1",
                    "url": "http://example.com",
                    "class": "event-important",
                    "start": moment().valueOf(), // Now in milliseconds
                    "end": moment().add(2, 'days').valueOf() // Now + 2 days in milliseconds
                },
                {
                    "id": 2,
                    "title": "Event 2",
                    "url": "http://example.com",
                    "class": "event-default",
                    "start": moment().add(1, 'days').valueOf(), // Now + 1 day in milliseconds
                    "end": moment().add(3, 'days').valueOf() // Now + 3 days in milliseconds
                },
            ],
            tmpl_path: "/path/to/libraries/bootstrap-calendar/calendar/tmpls/"
        });
    </script>
</body>
```

:warning: Be sure to set the path to templates using `tmpl_path` option.

:warning: Bootstrap Calendar works only with web paths, not locals ones. Be sure to use a web server (Apache, nginx, PHP built-in server, Symfony built-in server...) if you want to use it.

## Step 3 : Check if it works
Go to your favourite web browser and check your page. It should display the default calendar:

![Default calendar in your web browser](https://img15.hostingpics.net/pics/940533defaultcalendarlocal.png)

:information_source: If the calendar does not work, please open the browser console by tapping `F12` to see what's the problem and check the [common errors page](https://github.com/Serhioromano/bootstrap-calendar/wiki/Common-errors).
