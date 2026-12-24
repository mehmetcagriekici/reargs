---
title: ReArgs
emoji: ✍️
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 8000
pinned: false
---

# Reargs Similarity API

ReArgs is a semantic document analysis API that helps writers identify patterns and redundancies in their writing using AI.

## Live Demo

- App: https://mhmtcgrkc-reargs.hf.space
- Interactive docs (Swagger UI): https://mhmtcgrkc-reargs.hf.space/docs
- Hugging Face Space: https://huggingface.co/spaces/mhmtcgrkc/reargs

> **Note:** All ChromaDB routes (save, query and delete) are currently invalid and should not be used, because Chroma Cloud is being shut down. They are marked with ⚠️ below.

## Features

- File upload and processing (.txt, .md, .pdf)
- Automatic document mapping, similarity calculation and clustering
- Persistent storage of clusters in Chroma vector database
- Natural language query of similar clusters
- LLM-powered content generation from selected clusters
- Collection management (create / delete)

## Tech Stack

- Python 3.11+
- FastAPI
- ChromaDB
- Custom Reargs Engine & Reargs LLM modules
- PDF and Markdown processing utilities
- Uvicorn (ASGI server)
- Docker + multi-stage build

## API Endpoints

| Method | Endpoint                                              | Description                                                  | Request                                      | Response                          |
|--------|-------------------------------------------------------|--------------------------------------------------------------|----------------------------------------------|-----------------------------------|
| POST   | /similarities/                                        | Upload document and return clusters                          | UploadFile (txt/md/pdf)                      | ClusterResponse (id + clusters)   |
| POST   | /similarities/save/                                   | ⚠️ **Invalid** - Save clusters to a new Chroma collection                     | JSON: ChromaData (id, data)                  | Success message                   |
| GET    | /similarities/{collection_name}/{query}/{limit}       | ⚠️ **Invalid** - Search similar items in a collection                         | Path: collection_name, query, limit          | Documents + metadata              |
| DELETE | /similarities/delete/{collection_name}                | ⚠️ **Invalid** - Delete a Chroma collection                                   | Path: collection_name                        | Success message                   |
| POST   | /similarities/llm/{id}                                | Generate LLM content/response from selected clusters         | Path: id<br>Body: LLMRequest (clusters)      | LLMResponse (processed clusters)  |

## Installation & Running

The project uses pyproject.toml for dependency management

### Environment Variables

``` dotenv
   CHROMA_TENANT=your-chroma-tenant-id
   CHROMA_API_KEY=your-chroma-key
   CHROMA_DATABASE=your-chroma-database-name
   GEMINI_API_KEY=your-gemini-api-key
```

### Local Development
1. Prepare environment variables

2. Create and activate virtual environment 
   python -m venv .venv 
   source .venv/bin/activate 
		 
3. Install dependencies and project 
   pip install --upgrade pip 
   pip install -e .
			   
4. Run the API (development mode with auto-reload) 
   uvicorn src.main:app --reload --port 8000
				  
   For production-like run: 
   uvicorn src.main:app --host 0.0.0.0 --port 8000 --workers 4
						
### Running with Docker (recommended)
						
The repository includes a Dockerfile and docker-compose.yml.
						
1. Prepare environment variables
   
2. Build and start 
   docker compose up --build
										  
3. Access the API 
   http://localhost:8000 
   http://localhost:8000/docs  (interactive Swagger UI)
													  
4. Stop services 
   docker compose down
															   
## Docker Notes

- Multi-stage build → smaller final image 
- Uses CPU-only PyTorch 
- Runs as non-root user (appuser) 
- Single worker by default (can be adjusted in Dockerfile CMD) 
- Port 8000 exposed

## Deploying to Kubernetes

Manifests live under `k8s/` (namespace, deployment, service, ingress) and are assembled with `kustomize`.

1. Create the secrets (never commit real values — see `k8s/secret.example.yaml`):
   ```shell
   kubectl create secret generic reargs-secrets \
     --from-env-file=.env \
     --namespace=reargs
   ```
2. Point `k8s/kustomization.yaml` at your image — either edit `newName` directly, or:
   ```shell
   cd k8s && kustomize edit set image reargs=<your-dockerhub-username>/reargs:latest
   ```
3. Apply:
   ```shell
   kubectl apply -k k8s/
   ```

`.github/workflows/cd.yml` builds and pushes the image on every push to `main`, then renders the manifests (substituting `DOCKERHUB_USERNAME`) and uploads them as a `k8s-manifests` build artifact — it does not deploy to a live cluster.

`k8s/ingress.yaml` assumes an nginx ingress controller and a placeholder host; adjust `ingressClassName`/`host` for your cluster, or delete it and use `kubectl port-forward`/a `LoadBalancer` Service instead.
															   
## Usage Examples

- Upload document and get clusters

``` shell
curl -X POST "http://localhost:8000/similarities/" -F "file=@report.md"
```

- Save clusters to Chroma (⚠️ currently invalid)

``` shell
curl -X POST "http://localhost:8000/similarities/save/" -H "Content-Type: application/json" -d '{"id": "doc-abc123", "data": [...]}'
```
															   
- Query similar content (⚠️ currently invalid)

``` shell
curl "http://localhost:8000/similarities/doc-abc123/what%20is%20the%20main%20goal/5"
```
															   
- Generate LLM response 

``` shell
curl -X POST "http://localhost:8000/similarities/llm/doc-abc123" -H "Content-Type: application/json" -d '{"clusters": [...]}'
```
															   
- Delete collection (⚠️ currently invalid)

``` shell
curl -X DELETE "http://localhost:8000/similarities/delete/doc-abc123"
```
