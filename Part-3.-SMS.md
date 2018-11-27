<img width="1405" alt="screen shot 2018-11-27 at 1 47 42 pm" src="https://user-images.githubusercontent.com/43038812/49107349-14309f80-f24b-11e8-9e5a-e278196a0fc1.png">
Let's create a SMS alert whenever the scale takes a weight measurement.  

We are going to follow the Trigger notification setup process outlined [here](https://support.initialstate.com/hc/en-us/articles/360002992031-Adding-a-Trigger?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Smart%20Scale%20-%20%5BFUS%5D). 

1. Make sure your weight history data bucket is loaded.
2. Click on the bucket's settings (under its name) in the data bucket window.
3. Click on the Triggers tab.
4. Select the data stream to trigger on. You can use the drop-down list to select from existing streams once a data bucket has loaded or you can type in the stream name/key manually. In the example screenshot above, "Update" is selected.
5. Select the conditional operator, in this case 'match'.
6. Select the Trigger value that will trigger an action (manually type in the desired value). Type in lb if you are not using metric units or type in kg if you are using metric units. Whenever the stream "Update" contains "lb" (or "kg"), you will get a text message notification.
7. Click the '+' button to add the Trigger condition.
8. Enter your email address or phone number in the "Contacts to notify" field. 
9. Click the '+' button to add the contact information.
10. Input any verification code if adding a new phone number to complete setup.
11. Click the Done button at the bottom to return to the main screen.

Your trigger is now live and will fire when the condition is met.

![Messages](https://github.com/InitialState/smart-scale/wiki/img/sms.jpg)

Once setup is complete, you will get a SMS every time you weigh yourself that contains your weight, how much your weight changed since the last measurement, and a random joke / insult / compliment.  

[<< Part 3: Dashboard](Part-3.-Dashboard) - [Part 4: Conclusions >>](Part-4.-Conclusions)