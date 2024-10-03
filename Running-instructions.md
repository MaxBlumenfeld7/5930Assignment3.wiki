1. Clone repository into an enclosing folder
2. Open folder in VSC
3. Create a venv inside the enclosing folder
4. With venv active, run command "pip install -r 5930Assignment3\requirements.txt" (windows) or "pip3 install -r 5930Assignment3/requirements.txt" (mac)
5. the following steps are for part 1 and executed in the part 1 - Assign. 3 folder
5a. run iris_model.py to get the logistic regression model trained on the iris dataset
5b. test.py is a test file to double check if the model opens and loads correctly
5c. run App.py file and navigate to http://127.0.0.1:5000 to see "Hello, World!"
5d. paste the follow text to test the file with curl

> curl -X POST -H "Content-Type: application/json" \
> -d '{"features":[5.1, 3.5, 1.4, 0.2]}' \
> http://127.0.0.1:5000/predict

5e. The output should be

{
  "prediction": 0
}

6. the following steps are for part 2
6a. run the app.py file in the part2 folder. 
6b. navigate in browser to http://127.0.0.1:5000/predict. the link can also be found in the first line of the app.log file
6c. enter some words for prediction
7. the following steps are for the appendix
7a. the server.py file must have the model.py folder within the Appendix folder
7b. first run the server.py in a separate execution window from the client.py
7c. then run the client.py file, the output should be the following

{'prediction': 0}


