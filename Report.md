Flask processes HTTP requests in 6 steps. First it listens for the request. Upon receiving a request, it identifies the type (for example POST or GET). After receiving and identifying the request, it routes it to a specific function. The function then receives any data that came with the request. The function uses that data to do something. After that, flask assembles the HTTP response. After assembling the response, flask sends it back. 

The role of routes is that they tell requests where to go. I do not know what else to say about these. 

Data flows from the user through the web frontend to the flask host, which passes it to the model. once the model generates a response, it sends it back through the chain in reverse. 
