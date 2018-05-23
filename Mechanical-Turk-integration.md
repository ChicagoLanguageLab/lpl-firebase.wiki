Once you have an experiment coded, the next step is to be able to direct Mechanical Turk users to your experiment. Integrating experiments with Mechanical Turk requires one or two components:

1. An "ad page" or "HIT"
2. (optional) A CSV file with input data for each individual experiment

## The ad page 

In our experiments, "ad page" is synonymous with "HIT" (Human Intelligence Task). Since our studies are hosted externally, HITs serve three simple functions:

1. To provide workers with an overview of the experiment and the requirements they must meet;
2. To direct workers to the external study; and
3. To allow workers to be paid, by submitting the HIT with a code provided at the end of the experiment.

### The ad page template

A template for the ad page can be found in `/templates/basic`. There are a few places you will need to edit in order to customize the page. First, the URL linking to the experiment should be edited to reflect the URL of the experiment you have designed:

```JavaScript
// NOTE: Your study link goes here
var studyLink = 'YOUR_LINK';
```

Second, "Study title" should be changed to match the title you entered on the first tab:

```HTML
<div class="card mb-3">
    <div class="card-block">
        <h2>Study title</h2> <!-- EDIT THIS -->

        <p class="lead">Language Processing Laboratory, Department of Linguistics, University of Chicago</p>

        <div class="bs-callout bs-callout-danger">
            <h4 class="text-danger">Attention</h4>
            <p>Please do not complete this experiment more than once. You will not be paid for multiple submissions. Upon clicking the study link, you will be checked against our database of workers who have completed this study and will be alerted if you have already participated.</p>
        </div>
    [...]
    </div>
</div>
```

Finally, you will want to change the description and requirements to match your study:

```HTML
<h4 class="mt-5">Overview</h4>

<p>Describe the study here.</p> <!-- DESCRIPTION -->

<h4 class="mt-5">System Requirements</h4>

<h6 class="mb-2 text-muted">Web Browser</h6> <!-- BROWSER REQUIREMENTS -->

<p>This study works best in <strong>Chrome</strong> or <strong>Firefox</strong>. Compatibility with Internet Explorer, Safari, or other browers cannot be guaranteed.</p>

<h4 class="mt-5">Participant Requirements</h4> <!-- PARTICIPANT REQUIREMENTS -->
    
<div class="bs-callout bs-callout-warning">
    <h4 class="text-warning">Warning</h4>
    <p>If you do not meet these requirements, we cannot use your data. Please do not accept this HIT if you are not eligible.</p>
</div>

<p>In order to participate in this study, you <b>must</b> meet the following criteria:</p>

<ul class="styled">
    <li>You are <b>at least 18 years old</b>.</li>
    <li>You are <strong>native speaker</strong> of American English. For our purposes, you are a native speaker of American English if:</li>
    <ul><li>You were <b>born in the United States</b>.</li>
        <li>You <b>lived in the U.S. from birth through age 12</b>.</li>
        <li>The <b>members of the household you grew up in spoke primarily English.</b></li>
    </ul>
    <li>You have <strong>no history</strong> of history of hearing loss, language disorders, or communication disorders.</li>
    <li>You have <b>no history</b> of substance dependence, stroke, mental retardation, traumatic brain injury (with loss of consciousness lasting for more than one hour), multiple sclerosis, Parkinson's disease, Alzheimer's disease, Huntington's disease, schizophrenia, bipolar, autism, or ADHD.</li>
    <li>You are <b>not</b> currently experiencing major depression.</li>
</ul>
```

## Creating a HIT

### Initializing the project

When you log in to Mechanical Turk, click on the "Create" tab, and choose "New Project", the page will prompt you to choose a template. It does not matter with template you pick, because this will be completely overwritten. Once you have created the new HIT, simply paste your ad page's HTML in the editor. (See the [templates](https://github.com/ChicagoLanguageLab/lpl-firebase/tree/master/public/templates) folder for sample ad pages to build off of.)

The first thing you will see after creating a project is the "Enter Properties" tab. Here, you will be prompted to enter a title, short description, and set of keywords for your HIT. You will also need to enter the amount of compensation your HIT provides, the number of assignments to create per HIT (this will be 1 if you are using a CSV file as input; otherwise, it will be however many copies of the experiment you would like to run), and the time allotted for the assignment (generally, you should allow for at least double what you expect the HIT to require—this is because people will often accept HITs and then hold onto them for a while before actually starting them). 

It is *very important* that you include worker requirements for the HITs you create. Without requirements, any person from any country can complete the HIT. This leads to a large volume of poor-quality submissions. Our HITs, by default, do not require "master workers"; they require only that the worker have an approval rate >95% and be located in the US. You can find the "Worker Requirements" section at the very bottom of the "Enter Properties" tab of a given project.

### Adding code

The "Design Layout" tab allows you to design your HIT either using a rich text editor or by inputting HTML. Click the "source" button to switch to the HTML editor. Then, simply highlight (CTRL+A or CMD+A) the text in the editor and replace it by pasting in the HTML for your ad page. Click on "source" again to return to the rich text editor, and then click on "Preview" at the bottom of the page to view a preview of your ad page as if you are a worker.

## CSV input

Sometimes experiments require more complex input. For example, you might want to ensure that every possible permutation of your stimuli is seen by at least one person, rather than simply randomizing them. In this case, using a CSV file to define your stimuli ordering is your best bet. Another common case is when you experiment has multiple versions. Depending on the experiment, versions might be similar enough that they need only be specified by a URL parameter, e.g. `version=A`, rather than requiring separate code. In this case, you can create a CSV file specifying that there should be, e.g., 10 assignments with version A and 10 with version B, rather than creating two separate HIT templates.

When you define experiment parameters in a CSV file, you will need to reference them in your ad page and pass them along to your experiment page by appending them to the experiment link. This should come after the worker ID is added. Note that CSV headers are case- and whitespace-sensitive.

```JavaScript
var studyLink = 'https://language-processing-lab.firebaseapp.com/mturk/$experiment/experiment.html?';

if(workerId != '' && workerId != undefined) {
    studyLink += 'workerId=' + workerId;
} else {
    studyLink += 'workerId=temp';
}

var condition = "${condition}"; // "condition" is a header in your CSV file
studyLink += '&condition=' + condition;
```

### Publishing HITs that require CSV input

When you click "Publish", Mechanical Turk detects whether or not you have referenced any input variables (variables of the format `${variable_name}` and will prompt you to upload a CSV if there are any. The headers in your CSV file must match your variables exactly, and the number of lines in your file specifies how many HITs will be published.

## Survey codes

In order to pay workers, we need proof that they have completed the survey. Mechanical Turk also requires that there be at least one input field in a HIT—there can't just be a survey link and nothing else. This is where survey codes come in. The basic template is already set up to provide a survey code at the end of the survey:

```JavaScript
jsPsych.init({
    timeline: experiment.getTimeline(),
    show_progress_bar: true,
    display_element: $('#jspsych-target'),
    on_finish: function() {
      var code = jsPsych.data.getLastTrialData().code;
      $('#jspsych-target').html('<p class="lead">You have finished the experiment! Your responses have been saved.</p>' +
          '<p>Your survey code is <b>' + code + '</b>. Please enter this code into your HIT. ' +
          'You may then close this window.</p><p>If you have any questions or concerns, ' +
          'please do not hesitate to contact the lab at <a href="mailto:uchicagolanglab@gmail.com">uchicagolanglab@gmail.com</a>.</p>');
    }
});

var code = 'TURK' + jsPsych.randomization.randomID(10); // Can change tag and number of characters here

jsPsych.data.addProperties({
    code: code
});
```

Generally speaking, there isn't any editing required—the survey code will "just work". That said, it is sometimes useful to change the "tag" (in this case, "TURK") or the number of characters in the code, since this makes it easier to detect cheaters (people who reuse codes or attempt to construct fake codes).

### Lost survey codes

Sometimes people lose their survey code or need to input something other than the survey code (usually their Worker ID) for various reasons. Most of the time, workers will email the lab in such a case. Even if they don't, it's easy to confirm whether or not they completed the survey; all lab surveys are set up to save the Worker ID of the submitter, both within the data generated by jsPsych and as the title of the CSV file that is saved to Firebase Storage. A quick check for the offending Worker ID is sufficient to confirm that the worker did/didn't complete the survey.