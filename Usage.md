### Using the app

0. Navigate to the apps `/docs` endpoint (usually found at http://0.0.0.0:8000/docs or http://localhost:8000/docs). Alternatively, if for some reason that is not possible, you can send curl requests to the app. If navigated correctly, you should see a page similar to the following: ![A picture of the sukima backend open api.](https://github.com/OctaviusI/sukima/blob/main/page.png)
1. Register an user. This is done by clicking the ``api/v1/users/register'' endpoint on the UI, and clicking the ``Try it out`` button to edit the JSON being sent through the API with the appropriate username and password fields.  Make sure to set the ``permission_level`` to a value greater than 0 and give it a username/password combination. Then click ``execute``. Much of the other steps are done through the same manner. Note: Username/Password will not update if you try to re-register. 
2. Generate a token. Input the username/password but leave all other fields blank.
3. Log into the app by using the `Authorize` button, using your username/password. Ensure you set `Client Credientials Location` to Request Body.
4. Load you first model. For the purposes of debugging you may want to use a smaller model like `hakurei/gpt-j-random-tinier` (for testing only) by replacing the `model` field with the name of the model you want to use. Additionally, depending on if you're using an NVIDIA GPU or not, set the `device` field to "cuda" for NVIDIA GPUS and "cpu" for non-NVIDIA GPUs(might need to be updated if AMD GPUs can be leveraged). 
5. After the model's loading has been completed, use the `Get model list` function to check if your model is in the database and flagged as `ready`.
6. Use the `generate` function to test the model. Make sure to set the correct values for the `model` you have loaded, as well as add some text that you want the bot to reply to in the `prompt` value. Remove the 'soft_prompt' field, as otherwise it will give you an error unless you load a soft prompt through the ''/api/v1/softprompts/upload'' endpoint. If you received an HTTP response with the `output` field, congratulations! You've correctly set up the backend. 

##Common Errors 
1. Not Authorized: You just need to login with your generated username or password. 
2. 400 Bad Request: Detail: "Not approved". You've successfully authenticated, but you left the ``permission_level`` field at 0. You'll need to register a new username with this field set to a value greater than 0. 
3. 400 Bad Request: "Could not generate model! API Key not found...". This is a red herring, which can mean anything from misspelling the model, the model being taken down, or even putting an incorrect value in the ``device`` field in the load model endpoint. Generally, the middle or end of the error message will have more detailed information. 
4. 422 Malformed Syntax: The syntax of the JSON is malformed, meaning you likely forgot a comma or forgot to enclose a string value in quotation marks. The HTTP Response will tell you where the syntax is malformed, so a relatively benign error. 
5.  
