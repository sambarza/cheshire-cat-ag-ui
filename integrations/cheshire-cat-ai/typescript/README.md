# Cheshire Cat AI

AG-UI integration demo

Scope
-----

Basic demonstration of the compatibility of Cheshire Cat AI with the AG-UI protocol. This integration shows the minimal steps to run a Cheshire Cat AI v2 server locally and connect it to the AG-UI Dojo frontend for interactive testing.

Prerequisites
-------------

- `uv` helper CLI (used by the project)

Quick test steps
----------------

1. From the repo root, clone the development fork/branch of Cheshire Cat into the examples folder:

    ```shell
    cd integrations/cheshire-cat-ai/python/examples
    git clone --branch v2-agui-dojo https://github.com/sambarza/cheshire-cat-ai-core.git cheshire-cat-ai-core
    cd cheshire-cat-ai-core
    ```

2. Create a Python environment and activate it

    ```shell
    uv venv
    source .venv/bin/activate
    ```

3. Run Cheshire Cat AI

    ```shell
    uv run cat
    ```

4. Open another terminal in root directory of the `ag-ui` repository clone and run the dojo app

5. Visit [http://localhost:3000/cheshire-cat-ai](http://localhost:3000/cheshire-cat-ai)

What this repo demonstrates
---------------------------

 - Basic AG-UI compatibility: the Dojo receives token/stream events from Cheshire Cat AI and renders agentic interactions.
 - Minimal events plumbing between Cheshire Cat AI v2 and the AG-UI client.
 - LLMs are mocked; a fixed response is returned.
 - Tool calls are not implemented.
