# Process for verifying correctness
I'll address this on a feature-basis:

**Running the app**
- re-cloned `ping-puma` repository on development machine (OSX) and re-ran each command in the `How to Use` section
- ^ did the same on an Ubuntu machine

**Company, Guest, and Ping Models:**
- view in the Django shell or admin page to verify fields were correct and that a user could add a new model
- Django models and forms do a great job validating data, so I let them handle this and simply added some error-handling
in case something went wrong

**Importing models from JSON files:**
- Run script from terminal, then use shell/admin page/view to verify they were created

**Greeting message:**
- send template pings and verify the alert had correct values at different times of day 
(this would've been a great one to unit test, but I did so manually by checking at different parts of day)

**Specifying guest/company for templates:**
- After deciding on representing Guest/Company fields as dropdown forms and foreign keys, I was able to simply
select an option and test sending an alert

**Adding a new template / custom message:**
- Check the shell/admin page/UI to verify the new Ping model was saved
- Check terminal to make sure POST had successful 302 code  

**Generating final message output:**
- For templates: simply reviewing the alert in browser. Tested with different values and casing (how the bug was found
that resulted in lower-cased keywords returning as `undefined`.)
- For custom pings: viewing the history list contains new ping, and print message in terminal