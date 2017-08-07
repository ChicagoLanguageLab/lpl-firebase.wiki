This page provides a broad overview of the workflow for setting up online experiments and of how data moves through an experiment.

## Creating and deploying experiments 

Our lab's procedure for creating and deploying a new experiment consists of three major steps:

1. [Building](Building-an-experiment) the experiment as a standalone webpage (or set of webpages).
2. [Integrating](TODO) the experiment with Mechanical Turk and Firebase. This typically requires two sub-steps:

    - Passing data *to* the experiment through Mechanical Turk.
    - Passing data *from* the experiment to Firebase.

3. [Publishing](TODO) the experiment.

## Data flow 

For a basic experiment, data is passed in three stages:

1. Mechanical Turk passes data to the experiment's [ad page](TODO).
2. The ad page passes data to the webpage that is hosting the experiment.
3. The webpage passes data to Firebase. There are two components to this:
    - Sending data to the [database](TODO).
    - Sending data to [storage](TODO).

Additional stages can be added for any service that supports URL parameters. For example, you might send data from Mechanical Turk to a page hosted by JotForm and from this JotForm page to the experiment.