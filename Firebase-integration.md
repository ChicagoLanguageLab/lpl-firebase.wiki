The experiment template provided in `templates/basic` comes with Firebase integration implemented by default. In particular, it covers the following four functions.

### 1. Adding Firebase to the project

This takes place in two steps. First, Firebase and all necessary Firebase services must be included in `experiment.html`:

```HTML
<script src="https://www.gstatic.com/firebasejs/4.10.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/4.10.1/firebase-database.js"></script>
<script src="https://www.gstatic.com/firebasejs/4.10.1/firebase-storage.js"></script>
```

Then, the Firebase project must be initialized in `$experiment.main.js` so that the experiment can communicate with it:

```JavaScript
var config = {
    apiKey: "API_KEY",
    databaseURL: "https://PROJECT_NAME.firebaseio.com/",
    storageBucket: "gs://PROJECT_NAME.appspot.com"
};
firebase.initializeApp(config);
```

The API key can be found on the Project Settings page in the Firebase Console.

### 2. Checking the experiment's database for the worker's Worker ID

This prevents repeat attempts, but note that it doesn't prevent workers from attempting to cheat by entering the same code into their HIT multiple times or entering bogus codes.

The checking occurs in `$experiment.main.js`, using the following code:

```JavaScript
checkWorker(jsPsych.data.urlVariables().workerId, '$experiment').then(function(snapshot) {
    if(snapshot.val() && snapshot.val().complete == 1) {
      // Worker has done the experiment (or a similar one)
      clearInterval(loadInterval);
      $('#load-text').remove();
      showError();
    }
    else {
      // Worker has not done the experiment before
      attemptLoad("resources/data/$experiment.data.json");
    }
}
```

### 3. Saving data to Firebase Storage

By default, this happens at the very end of the experiment, right before the worker is given their study code. You can choose how often to save workers' data as they take the study. Simply call `saveData(jsPsych.data.dataAsCSV(), dataRef);` within a trial (usually within `on_finish`) to save all data up to the current trial.

_Subsequent saves will overwrite the previous data._

### 4. Adding the worker to the database

This creates a record in the database consisting of the worker's worker ID, which can then be checked (Step 1). Typically this is done at the end of the last trial, but it can be done at any time by calling `addWorker(params.workerId, "$experiment");`.