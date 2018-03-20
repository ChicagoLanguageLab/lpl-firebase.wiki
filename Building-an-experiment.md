At minimum, experiments are built using HTML, CSS, and JavaScript. Nearly all experiments to date have also relied on the following libraries:

- [jQuery](https://jquery.com/)
- [Bootstrap](https://v4-alpha.getbootstrap.com/)
- [Underscore.js](http://underscorejs.org/)
- [jsPsych](http://www.jspsych.org/)

Some past experiments have also made use of [Handlebars](http://handlebarsjs.com/). However, this is no longer our standard practice. If possible, write a custom plugin for jsPsych, instead.

You should have a general understanding of these libraries, as well as the basics of HTML, CSS, and JavaScript, before you attempt to build your own experiment.

## Key components of an experiment

### experiment.html

This file contains the HTML backbone of the experiment. In most cases, it is quite minimalistic and will look something like this: 

    <!doctype html>
    <html>
        <head>
            <title>Language Processing Study</title>
    
            <meta charset="utf-8">
            <meta http-equiv="X-UA-Compatible" content="IE=edge">
            <meta name="viewport" content="width=device-width, initial-scale=1">
            
            <!-- CSS and JavaScript includes here -->
            ...
            <!-- End includes -->
        </head>
        <body>
          <div id="progress-bar"></div>
          <div id="jspsych-target"><div id="load-text" class="very-large">Loading experiment</div></div>
        </body>
    </html>

This file should be placed in the public directory inside a folder that provides a descriptive name for the experiment. For example, the HTML page that contains our "adaptation" experiment is located at `adaptation/experiment.html`. Any other HTML files required by the experiment should be kept in the same folder.

### ad.html

This file contains the HTML code for the page used to advertize the experiment on Amazon Mechanical Turk. Please see [Integrating an experiment with other services](Integrating-an-experiment-with-other-services) for more information on ad pages.

### $experiment.main.js

This file runs your experiment. In a very small experiment, it might serve to both create the experiment's structure and initialize it in jsPsych; in a more complex experiment, it can create an instance of your Experiment class (see below) and initialize it. This file, and all other JavaScript files, should be placed in `$experiment/resources/js/`. For example, `adaptation.main.js` is located at `adaptation/resources/js/adaptation.main.js`.

### $experiment.experiment.js

In complex experiments, this file houses the constructor for the Experiment class. For example, `adaptation.main.js` contains the constructor for the `AdaptationExperiment` class, which is used to create an instance of the experiment based on parameters collected from `adaptation.data.json` and from any parameters passed via the URL. It should be kept in the same location as `adaptation.main.js`.

### $experiment.data.json

This file holds static data for your experiment. At a minimum, it contains the values that make up the _preamble_ (welcome text, consent form, demographics form, and initial instructions) of the experiment. Anything you want to store–conditions, file names, etc.—can go in here. It is stored in `$experiment/resources/data/`.

### $experiment.data.js

_Important: The use of an $experiment.data.js file is no longer the lab's preferred method for housing static input data. Please use JSON instead. For an example of how to do this, please refer to the adaptation experiment._

In older or not-yet-refactored experiments, static data required by the experiment is contained in a file titled `$experiment.data.js` and is stored in `$experiment/resources/data/`. For example, a global list of audio file names would be defined in `$experiment.data.js` like so:

    # $experiment/$experiment.data.js
    # Contains static data for $experiment

    audio_files = ['foo.wav', 'bar.wav', 'baz.wav'];

## Writing an experiment

### Overview 

All of our experiments are written using the jsPsych framework. jsPsych compartmentalizes the various parts of an experiment using *plug-ins*. For example, the `instructions` plug-in displays multi-page instructions, the `text` plug-in displays simple text, and the `single-stim` plug-in presents a stimulus (for example, and image or a word) and allows the subject to respond using the keyboard.

To get started building a basic "Hello, world!" experiment, please see [this guide](http://docs.jspsych.org/tutorials/hello-world/) from the jsPsych docs. Once you have done this, you can follow the guide on setting up a [simple reaction-time task](http://docs.jspsych.org/tutorials/rt-task/).

### Structure

A complete experiment contains the following items:

- Pre-experiment
    - Welcome message
    - Consent form
    - Demographic questions
- Experiment
    - Instructions, tasks, etc.
- Post-experiment
    - Thank-you message
    - Survey code<sup>[1](#footnote1)</sup>


Contrary to jsPsych's "Hello, world!" tutorial, I prefer to use HTML files _only_ for HTML, with all JavaScript and CSS code contained their own files. Thus, my version of the "Hello, world!" experiment would look something like this:

`experiment.html`:

    <!doctype html>
    <html>
        <head>
            <title>My experiment</title>

            <script src="../static/lib/jquery-3.2.1/js/jquery.min.js"></script>
            <script src="../static/lib/jspsych-5.0.3/js/jspsych.js" type="text/javascript"></script>
            <script src="../static/lib/jspsych-5.0.3/plugins/jspsych-text.js" type="text/javascript"></script>
            <script src="../static/js/hello-world/hello-world.main.js"></script>

            <link href="../static/lib/jspsych-5.0.3/css/jspsych.css" rel="stylesheet" type="text/css"></link>
        </head>
        <body>
        </body>
    </html>

`hello-world.main.js`:

    var hello_trial = {
        type: 'text',
        text: 'Hello world!'
    }

    $(document).ready(function() {
        jsPsych.init({
            timeline: [ hello_trial ]
        });
    });

***

<a name="footnote1">1</a>: See [Integrating an experiment with other services](Integrating-an-experiment-with-other-services) for more information on survey codes.