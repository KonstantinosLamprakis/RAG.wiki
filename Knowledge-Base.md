# RAG

## Definition: 
- Retrieval-Augmented Generation is a technique in AI/NLP where a model combines retrieved external documents with language generation.

## RAG VS Traditional LLMS
- in RAG responses are based on facts and solid knowledge source and usually its more accurate e.g. ask an LLM what will be the weather tomorrow and if its not connected to the internet maybe it will give you a false response
- RAG doesn't need to be completely retrained every time you want it to learn a new information

## RAG Architecture
- user ask a question
- a framework(langchain) will do a semantic search at vector db, which will be generated based on old and new sources of data
- the reponse will be sent to an LLM which will generate the final response for the user

# Python

## pip
- pip install packageName: it will install package globally
- python -m venv venv: it creates a virtual env files in current folder
- source venv/bin/activate: it activates this env
  - once its activated then pip install command will install any package only locally to this specific virtual env, no matter in which folder is the pip exexuted
  - once you kill terminal session and re-initialize it you nee to run again this activation command, otherwise pip will install pkgs globally again
- pip freeze > requirements.txt: creates a requirements file from current env
- pip install -r requirements.txt: install all pkgs contained in requirements

# Vectors
- In traditional dbs if you want to store media e.g. audio you need to convert it to base64 which is very long and difficult to search for.
- In contrast, storing this in a vector, it basically generates/stores some numbers based on specific attributes and based on similarity can compare different files to each others.