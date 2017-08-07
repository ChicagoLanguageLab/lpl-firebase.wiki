At a minimum, experiments are built using HTML, CSS, and JavaScript. All experiments to date have also relied on the following libraries and frameworks:

- [jQuery](https://jquery.com/)
- [Bootstrap](https://v4-alpha.getbootstrap.com/)
- [Underscore.js](http://underscorejs.org/)
- [jsPsych](http://www.jspsych.org/)

You should have a general understanding of these, as well as the basics of HTML, CSS, and JavaScript, before you attempt to build your own an experiment.

## Key components of an experiment

### experiment.html

The file containing an experiment's HTML code is titled `experiment.html` and should be placed in a folder that provides a descriptive name for the experiment. For example, the HTML page that contains our "adaptation" experiment is located at `adaptation/experiment.html`.

### main.js

The JavaScript required to run an experiment is contained in a file named `main.js`, which should be placed in `static/js/$experiment_name/`. For example, the `main.js` belonging to the "adaptation" experiment is located at `static/js/adaptation/main.js`.

Contrary to the jsPsych tutorial, I prefer to use HTML files *only* for HTML, with all JavaScript and CSS code in their own files. Thus, my version of the "Hello, world!" tutorial would look something like this:

`experiment.html`:

    <!doctype html>
    <html>
        <head>
            <title>My experiment</title>
            <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
            <script src="jspsych-5.0/jspsych.js"></script>
            <script src="jspsych-5.0/plugins/jspsych-text.js"></script>
            <script src="main.js"></script>
            <link href="jspsych-5.0/css/jspsych.css" rel="stylesheet" type="text/css"></link>
        </head>
        <body>
        </body>
    </html>

`main.js`:

    var hello_trial = {
        type: 'text',
        text: 'Hello world!'
    }

    jsPsych.init({
        timeline: [ hello_trial ]
    })

### data.js

Static data for the experiment should be contained in the `data.js` file and should be in the same location as `main.js`. For example, if you need to store a global list of audio file names, you would place it in `data.js` like so:

    # $experiment_name/data.js
    # Contains static data for $experiment_name

    audio_files = ['foo.wav', 'bar.wav', 'baz.wav'];

### utils.js

At present, `utils.js` is confusing and should be changed. Many experiments have two:

- `static/js/$experiment_name/utils.js` contains functions specific to `$experiment_name`. 
- `static/js/utils/utils.js` contains functions that are used in multiple experiments. 

To keep things uncluttered, I prefer to leave `main.js` for declaring the experiment structure and initializing the experiment *only*, while all functions that are required to actually create experiment blocks goes in `static/js/$experiment_name/utils.js`. However, there is at present overlap between the more general `utils.js` file and the experiment-specific ones, not to mention the confusing naming.

#### Overview 

All of our experiments are written using the jsPsych framework. jsPsych compartmentalizes the various parts of an experiment using *plug-ins*. For example, the `instructions` plug-in displays multi-page instructions, the `text` plug-in displays simple text, and the `single-stim` plug-in presents a stimulus (for example, and image or a word) and allows the subject to respond using the keyboard.

To get started building a basic "Hello, world!" experiment, please see [this guide](http://docs.jspsych.org/tutorials/hello-world/) from the jsPsych docs. Once you have done this, you can follow the guide on setting up a [simple reaction-time task](http://docs.jspsych.org/tutorials/rt-task/).

#### Structure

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

So far, all of these items have been included in a single HTML document, but this is messy. Plans to refactor existing code are in the works.

***

<a name="footnote1">1</a>: See [Integrating an experiment with other services](Integrating-an-experiment-with-other-services) for more information on survey codes.