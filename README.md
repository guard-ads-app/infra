# ADS APP Infrastructure

This repository contains the setup to run the backend services for AdsApp, including:

- **[Qdrant](https://qdrant.tech/):** A vector database used for semantic search.
- **[n8n](https://n8n.io/):** Workflow automation platform used for moderation and classification of ads.

## Included Services

- **Qdrant:** Stores vectors and enables fast semantic search.
- **n8n:** Automates tasks such as content moderation and ad classification with custom workflows.

## How to Run

1. Make sure Docker and Docker Compose are installed.
2. Run:

   ```bash
   docker-compose up -d
   ```
3. Access n8n at http://localhost:5678,, first register or access with

    - User: admin
    - Password: admin

4. Qdrant will be available on ports 6333 and 6334 for API connections.

5. Create collection in Qdrant, for example:

    ```
    curl -X PUT "http://localhost:6333/collections/ads_vectors" \
    -H 'Content-Type: application/json' \
    -d '{
        "vectors": {
        "size": 384,
        "distance": "Cosine"
        }
    }'
    ```
    **ads_vectors:** name of the c ollection

6. Show all points of a collection, for example

    ```
    curl -X POST "http://localhost:6333/collections/ads_vectors/points/scroll" \
    -H "Content-Type: application/json" \
    -d '{
            "with_vector": true,
            "with_payload": true,
            "limit": 10
        }'
    ```

7. Show a point of a collection, for example:

    ```
    curl -X GET "http://localhost:6333/collections/ads_vectors/points/31
    ```
    **31:** point ID

## n8n Export File

The exported n8n workflow file [n8n-flows.json](n8n-flows.json) contains an automated moderation and classification flow designed to simulate OpenAI's content moderation and classification API in a single step. The workflow operates as follows:

- **Webhook Trigger:** Receives incoming POST requests containing a text field to be analyzed.

- **HTTP Request Node:** Sends the received text to an internal API that performs combined moderation (toxicity detection) and classification (categorizing the text into predefined categories).

- **Edit Fields (Set) Node:** Processes and reformats the API response, generating:

    - **isSafe:** a boolean flag indicating whether the text is non-toxic (true if not toxic).

    - **category:** the assigned category of the input text.

- **Respond to Webhook Node:** Returns the reformatted moderation and classification result back to the requester.

This flow enables seamless integration of content moderation and categorization in your workflows, simulating the OpenAI moderation + classification API behavior but without additional costs.

Can you see the n8n run locally in ![](screenshot_n8n.png)
