# RAG VS Traditional LLMS
- in RAG responses are based on facts and solid knowledge source and usually its more accurate e.g. ask an LLM what will be the weather tomorrow and if its not connected to the internet maybe it will give you a false response
- RAG doesn't need to be completely retrained every time you want it to learn a new information

# RAG Architecture
- user ask a question
- a framework(langchain) will do a semantic search at vector db, which will be generated based on old and new sources of data
- the reponse will be sent to an LLM which will generate the final response for the user