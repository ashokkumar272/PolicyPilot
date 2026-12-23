# PolicyPilot

Retrieval-augmented question answering over insurance policy documents, built with FastAPI and React.

## Trace an answer to a policy

Try a sample document containing the sentence “The policy covers accidental damage but excludes gradual wear.” Upload it through the interface, ask whether gradual wear is covered, then compare the answer with the passage returned by search. Ask for the deductible as a second check. The sample provides no amount.

The [FastAPI routes](backend/app/api.py) expose the pipeline in three steps.

| Endpoint | Purpose |
| --- | --- |
| `POST /upload` | Add a document for indexing. |
| `GET /search/{query}` | Inspect passages relevant to the question. |
| `POST /process` | Ask a question using retrieved context. |

## Local development

Use Python 3.11, Node.js 18+ and an Azure OpenAI deployment. In a shell with a Python virtual environment activated, run the following.

~~~sh
git clone https://github.com/ashokkumar272/PolicyPilot.git
cd PolicyPilot
cd backend
python -m pip install -r requirements.txt
cp .env.example .env
~~~

Set `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT` and `AZURE_OPENAI_DEPLOYMENT_NAME` in `backend/.env`. Start the server from the same directory.

~~~sh
python -m uvicorn app.api:app --reload --port 8000
~~~

Check http://localhost:8000/health and open http://localhost:8000/docs for request schemas. From a second terminal at the repository root, start the React client.

~~~sh
cd frontend
npm install
npm start
~~~

Open http://localhost:3000. For hosting instructions, see the [Azure deployment guide](AZURE_DEPLOYMENT.md).

## Credits

The original project documentation credits [Rajat Singh](https://github.com/rajatsinghten) as lead developer.

## 📝 License

This project is licensed under the MIT License.
