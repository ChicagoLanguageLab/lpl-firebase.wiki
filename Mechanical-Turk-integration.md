# Mechanical Turk integration

Once you have an experiment coded, the next step is to be able to direct Mechanical Turk users to your experiment. Integrating experiments with Mechanical Turk requires one or two components:

1. An "ad page" or "HIT"
2. (optional) A CSV with input data for each individual experiment

## The ad page 

In our experiments, "ad page" is synonymous with "HIT" (Human Intelligence Task). Since our studies are hosted externally, HITs serve three simple functions:

1. To provide workers with an overview of the experiment and the requirements they must meet;
2. To direct workers to the external study; and
3. To allow workers to be paid, by submitting the HIT with a code provided at the end of the experiment.

### Creating a HIT

When you log in to Mechanical Turk, click on the "Create" tab, and choose "New Project", the page will prompt you to choose a template. It does not matter with template you pick, because this will be completely overwritten. Once you have created the new HIT, simply paste your ad page's HTML in the editor. (See the [templates](https://github.com/ChicagoLanguageLab/lpl-firebase/tree/master/public/templates) folder for sample ad pages to build off of.)

Our HITs, by default, do not require "master workers" and require only that the worker have an approval rate >95% and be located in the US.

## CSV input

Sometimes experiments require more complex input. For example, you might want to ensure that every possible permutation of your stimuli is seen by at least one person, rather than simply randomizing them. In this case, using a CSV file to define your stimuli ordering is your best bet. Another common case is when you experiment has multiple versions. Depending on the experiment, versions might be similar enough that they need only be specified by a URL parameter, e.g. `version=A`, rather than requiring separate code. In this case, you can create a CSV file specifying that there should be, e.g., 10 assignments with version A and 10 with version B, rather than creating two separate HIT templates.

When you define experiment parameters in a CSV file, you will need to reference them in your ad page and pass them along to your experiment page by appending them to the experiment link. This should come after the worker ID is added:

    var studyLink = 'https://language-processing-lab.firebaseapp.com/mturk/$experiment/experiment.html?';

    if(workerId != '' && workerId != undefined) {
        studyLink += 'workerId=' + workerId;
    }
    else {
        studyLink += 'workerId=temp';
    }

    var condition = "${condition}"; // "condition" is a header in your CSV file
    studyLink += '&condition=' + condition;

### Publishing HITs that require CSV input

When you click "Publish", Mechanical Turk detects whether or not you have referenced any input variables (variables of the format `${variable_name}` and will prompt you to upload a CSV if there are any. The headers in your CSV file must match your variables exactly, and the number of lines in your file specifies how many HITs will be published.