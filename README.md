### Multi-Agent E-Commerce System

**English** | [Español](README.es.md)

Course project for *Knowledge Engineering and Intelligent Distributed Systems* (ECSDI) at FIB-UPC (Barcelona): an educational multi-agent e-commerce prototype in Python. Agents handle catalog search, order orchestration, logistics, payments, returns and customer feedback. They coordinate over HTTP using FIPA-ACL messages and a shared OWL/RDF ontology.

**Tech:** Python, Flask, RDFLib, OWL/RDF (Turtle), FIPA-ACL over HTTP, unit tests with `unittest`. Agent names and code identifiers are in Spanish.

## Project structure

- `ontology/`: OWL/RDF ontology of the e-commerce domain.
  - `comercio_electronico.ttl`: main ontology in Turtle.
  - `catalog-v001.xml`: auxiliary XML catalog for OWL tools.
- `doc/`: documentation generated as an annex.
  - `Documentación práctica ECSDI.pdf`: project report (in Spanish).
  - `ontology/comercio_electronico.html`: ontology documentation generated automatically with PyLODE.
  - `ontology/comercio_electronico.docx`: Word version of the automatic documentation.
  - `pdtool/defaultreport_2026-06-05/`: HTML report and diagrams generated from PDT.
- `src/`: Python implementation of the multi-agent prototype.
  - `develop.sh`: starts the full stack locally (recommended).
  - `distributed.sh`: starts a single agent for distributed deployment.
  - `JUEGOS-PRUEBA.md`: reproducible test scenarios for the web interface.
  - `requirements.txt`: Python dependencies.
  - `agents/`: the system's executable agents.
  - `utilities/`: shared utilities for RDF, FIPA-ACL, HTTP, the catalog and the runtime.
  - `tests/`: unit tests.
- `pdtool/`: PDT model and generated reports for the design phase.
- `README.md`: general overview of the repository and how to run it.

## Implementation

The implementation in `src/` uses Flask to expose HTTP endpoints and RDFLib to build and process RDF graphs. Business messages are sent as RDF graphs wrapped in a minimal FIPA-ACL envelope. Agents discover each other through a FIPA directory service (`agents.directorio`).

Agents from the PDT design:

- `agents.agente_catalogo` (catalog agent): searches products in the in-memory RDF catalog.
- `agents.agente_comerciante` (merchant agent): receives orders, generates the invoice, and coordinates multi-centre logistics, payment, feedback and external sellers; groups order lines into batches.
- `agents.agente_logistico` (logistics agent): reserves stock, creates shipping batches and negotiates transport (Contract Net) with several registered carriers.
- `agents.agente_financiero` (finance agent): charges orders and coordinates refunds through the payment provider.
- `agents.agente_feedback` (feedback agent): records purchases pending review, collects ratings and makes basic recommendations.
- `agents.agente_devolucion` (returns agent): validates returns, coordinates pickup and requests the refund from the finance agent.

Supporting components:

- `agents.directorio`: agent registration and discovery.
- `agents.transportista`: internal carrier; answers transport offers.
- `agents.transportista_externo`: third-party carrier (code outside the core system).
- `agents.proveedor_pagos`: simulated external payment gateway.
- `agents.vendedor_externo`: external seller; announces products and receives shipping notices.
- `agents.asistente`: web interface and API of the virtual assistant.

Implemented extensions:

- **Multiple logistics centres**: two centres (Barcelona and Madrid). The merchant contacts them in order of proximity, and each one serves the lines it can cover.
- **Several carriers**: Express and Eco compete through Contract Net; the logistics centre picks the best offer.
- **Batches**: the merchant groups order lines before notifying the logistics centres (configurable debounce window).
- **Distributed deployment**: each agent can run on a different machine by announcing itself with `--open --hostaddr <ip>`.

Main demo flow:

1. The assistant (web interface) sends a search request to `AgenteCatalogo`.
2. The catalog returns the products that meet the RDF constraints.
3. The assistant sends an order to `AgenteComerciante`.
4. The shop generates the invoice and delegates logistics to one or more centres.
5. Each centre reserves stock, groups batches and negotiates transport.
6. The shop notifies the finance agent of the payment and the feedback agent of the purchase.
7. The user can rate the purchase, request a return or receive recommendations.

## Requirements

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r src/requirements.txt
```

Main dependencies:

- `Flask`: HTTP servers for the agents.
- `requests`: HTTP calls between agents.
- `rdflib`: building, reading and serializing RDF graphs.

## Running locally (recommended)

The easiest way to start the whole system:

```bash
cd src
bash develop.sh
```

The script starts all agents with the directory and registers:

- Directory (9000)
- Express carrier (9003) and Eco carrier (9011)
- Logistics centres Barcelona (9002) and Madrid (9012)
- Payment provider (9004), finance (9005), feedback (9007)
- Merchant (9001), catalog (9006), external seller (9008)
- Returns (9009) and assistant (9010)

Assistant web interface: `http://127.0.0.1:9010/iface`

Test scenarios (JP-01…JP-19): [`src/JUEGOS-PRUEBA.md`](src/JUEGOS-PRUEBA.md)

Directory status: `http://127.0.0.1:9000/info`

Pending reviews (feedback): `http://127.0.0.1:9007/status`

To start the stack with a network IP (e.g. behind NAT):

```bash
DIR_HOST=10.0.0.10 HOSTADDR=10.0.0.10 bash src/develop.sh
```

## Distributed execution

To run the agents on several computers, all of them must be on the same network and able to reach the computer running the directory. A full run means opening one terminal per agent and starting them in the order below. You can test the same setup locally by using `127.0.0.1` as the IP of every agent.

The basic IP rule:

- `DIR_HOST`: IP of the computer running `DirectoryService`.
- `HOSTADDR`: IP of the computer where that agent is being started.
- `PROVEEDOR_HOSTADDR`: IP of the payment provider, only if `AgenteFinanciero` runs on another machine.

On Linux you can see each machine's IP with:

```bash
hostname -I
```

From the repository root, use `bash src/distributed.sh` to avoid execution-permission problems. Agents that need a fixed URL of another agent that has not started yet are launched directly with `python -m`.

Example setup:

- Directory, PC1: `10.0.0.1`
- Carriers, PC2/PC3/PC4: `10.0.0.2`, `10.0.0.3`, `10.0.0.4`
- Logistics centres, PC5/PC6: `10.0.0.5`, `10.0.0.6`
- Payment provider, PC7: `10.0.0.7`
- Finance, PC8: `10.0.0.8`
- Feedback, PC9: `10.0.0.9`
- Merchant, PC10: `10.0.0.10`
- Catalog, PC11: `10.0.0.11`
- External seller, PC12: `10.0.0.12`
- Returns, PC13: `10.0.0.13`
- Assistant/UI, PC14: `10.0.0.14`

In each terminal:

```bash
source .venv/bin/activate
```

Recommended start order. It prevents agents such as `catalogo`, `comerciante` or `asistente` from falling back to local `127.0.0.1` URLs when they cannot find their dependencies in the directory:

Terminal 1 - Directory (PC1):

```bash
HOSTADDR=10.0.0.1 bash src/distributed.sh directorio 9000
```

Terminal 2 - Carriers (PC2, PC3 and optionally PC4):

```bash
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.2 bash src/distributed.sh transportista_express 9003
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.3 bash src/distributed.sh transportista_eco 9011
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.4 bash src/distributed.sh transportista_externo 9014
```

Terminal 3 - Logistics centres (PC5 and PC6):

```bash
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.5 bash src/distributed.sh cl_bcn 9002
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.6 bash src/distributed.sh cl_mad 9012
```

Terminal 4 - Payment provider (PC7):

```bash
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.7 bash src/distributed.sh proveedor_pagos 9004
```

Terminal 5 - Finance agent (PC8):

```bash
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.8 PROVEEDOR_HOSTADDR=10.0.0.7 bash src/distributed.sh financiero 9005
```

Terminal 6 - Feedback agent (PC9):

```bash
PYTHONPATH=src python -m agents.agente_feedback \
  --port 9007 \
  --dir http://10.0.0.1:9000 \
  --open \
  --hostaddr 10.0.0.9 \
  --assistant-url http://10.0.0.14:9010
```

This agent is launched directly with `python -m` because `distributed.sh` does not expose `--assistant-url`. This way the feedback agent knows the assistant's URL even if the assistant starts later.

Terminal 7 - Catalog (PC11):

```bash
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.11 bash src/distributed.sh catalogo 9006
```

Terminal 8 - Merchant (PC10):

```bash
PYTHONPATH=src python -m agents.agente_comerciante \
  --port 9001 \
  --dir http://10.0.0.1:9000 \
  --open \
  --hostaddr 10.0.0.10 \
  --vendedor-externo-url http://10.0.0.12:9008
```

This agent is launched directly with `python -m` because the external seller starts later, so the merchant does not fall back to `127.0.0.1:9008`.

Terminal 9 - External seller (PC12):

```bash
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.12 bash src/distributed.sh vendedor_externo 9008
```

Terminal 10 - Returns agent (PC13):

```bash
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.13 bash src/distributed.sh devolucion 9009
```

Terminal 11 - Assistant/UI (PC14):

```bash
DIR_HOST=10.0.0.1 HOSTADDR=10.0.0.14 bash src/distributed.sh asistente 9010
```

Then open the interface in the browser:

```text
http://10.0.0.14:9010/iface
```

Useful checks:

- Directory: `http://10.0.0.1:9000/status`
- Feedback: `http://10.0.0.9:9007/status`
- Assistant/UI: `http://10.0.0.14:9010/iface`
- If a log shows `127.0.0.1`, that agent did not discover its dependency: restart it after starting the dependency.
- If you see `No route to host`, it is not a code error: the machines cannot see each other on the network, or a firewall is blocking them.

Optional console demos:

If you run them against distributed agents, replace `127.0.0.1` with the IP of the machine where each agent runs.

Purchase demo:

```bash
source .venv/bin/activate
PYTHONPATH=src python -m assistant_demo --catalog-url http://127.0.0.1:9006/comm --shop-url http://127.0.0.1:9001/comm
```

The demo also accepts parameters to change the search and the delivery details:

```bash
PYTHONPATH=src python -m assistant_demo \
  --search-name iphone \
  --max-price 1300 \
  --city Barcelona \
  --street "Carrer Mallorca 401" \
  --postal-code 08013 \
  --country Espana \
  --priority 1
```

Feedback demo (rating; with `--simulate-notify` no previous purchase is needed):

```bash
source .venv/bin/activate
PYTHONPATH=src python -m feedback_demo --feedback-url http://127.0.0.1:9007/comm --simulate-notify
```

After `assistant_demo`, rate the returned order:

```bash
PYTHONPATH=src python -m feedback_demo --feedback-url http://127.0.0.1:9007/comm --pedido-id PED-XXXXXXXX --product-id P-IPHONE19
```

Pending reviews: `http://127.0.0.1:9007/status`

Full return demo (buys a product and requests its return):

```bash
source .venv/bin/activate
PYTHONPATH=src python -m devolucion_demo --catalog-url http://127.0.0.1:9006/comm --shop-url http://127.0.0.1:9001/comm --devolucion-url http://127.0.0.1:9009/comm
```

To return an already completed order that is still in the shop's memory:

```bash
PYTHONPATH=src python -m devolucion_demo --pedido-id PED-XXXXXXXX --product-id P-IPHONE19 --devolucion-url http://127.0.0.1:9009/comm
```

## Running on Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r src\requirements.txt
cd src
bash develop.sh
```

If bash is not available, start the stack agent by agent (same ports as `develop.sh`):

```powershell
$env:PYTHONPATH="src"
python -m agents.directorio --port 9000 --open --hostaddr 127.0.0.1
python -m agents.transportista --port 9003 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1 --tarifa-base 4.50 --tarifa-kg 1.75 --tarifa-dia 0.80
python -m agents.transportista --port 9011 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1 --tarifa-base 3.00 --tarifa-kg 2.50 --tarifa-dia 0.50
python -m agents.agente_logistico --port 9002 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1 --center-id CL-BCN --center-city Barcelona --dist 130
python -m agents.agente_logistico --port 9012 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1 --center-id CL-MAD --center-city Madrid --dist 500
python -m agents.proveedor_pagos --port 9004 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1
python -m agents.agente_financiero --port 9005 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1 --provider-url http://127.0.0.1:9004
python -m agents.agente_feedback --port 9007 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1
python -m agents.agente_comerciante --port 9001 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1
python -m agents.agente_catalogo --port 9006 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1
python -m agents.vendedor_externo --port 9008 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1 --announce-products
python -m agents.agente_devolucion --port 9009 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1
python -m agents.asistente --port 9010 --dir http://127.0.0.1:9000 --open --hostaddr 127.0.0.1
```

Web interface: `http://127.0.0.1:9010/iface`

## Ports

| Port | Component |
| --- | --- |
| 9000 | `DirectoryService` |
| 9001 | `AgenteComerciante` (merchant) |
| 9002 | `CentroLogisticoBCN` (logistics centre Barcelona) |
| 9003 | `TransportistaExpress` (Express carrier) |
| 9004 | `ProveedorPagos` (payment provider) |
| 9005 | `AgenteFinanciero` (finance) |
| 9006 | `AgenteCatalogo` (catalog) |
| 9007 | `AgenteFeedback` (feedback) |
| 9008 | `VendedorExterno` (external seller) |
| 9009 | `AgenteDevolucion` (returns) |
| 9010 | `AsistenteVirtual` (virtual assistant, web interface) |
| 9011 | `TransportistaEco` (Eco carrier) |
| 9012 | `CentroLogisticoMAD` (logistics centre Madrid) |
| 9014 | `TransportistaExterno` (external carrier, optional) |

## Tests

Unit tests are in `src/tests/`:

```bash
source .venv/bin/activate
PYTHONPATH=src python -m unittest discover -s src/tests -v
```

## Documentation

| Resource | Content |
| --- | --- |
| `doc/Documentación práctica ECSDI.pdf` | Project report (in Spanish) |
| `src/JUEGOS-PRUEBA.md` | Reproducible test scenarios |
| `src/README.md` | Quick guide to the `src/` directory |

## Ontology

The project's main ontology is in:

- `ontology/comercio_electronico.ttl`

The documentation generated automatically with PyLODE is available as an annex:

- `doc/ontology/comercio_electronico.html`
- `doc/ontology/comercio_electronico.docx`

To regenerate the HTML documentation:

```bash
pylode ontology/comercio_electronico.ttl -o doc/ontology/comercio_electronico.html -c true -s -p ontpub
```

To generate the Word version from the HTML:

```bash
pandoc doc/ontology/comercio_electronico.html -f html -t docx -o doc/ontology/comercio_electronico.docx
```

This automatic documentation is meant as a reference annex.

## Authors

- Eduard Corrons
- Mohamed Dari
- Ishak Felfoul
