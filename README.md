Jostens – AI Sourcing Advisor POC
Complete AWS project: architecture, features, Python code, VS Code development and deployment
Based on the six screenshots you uploaded, the project is an AI Sourcing Advisor POC using AWS, Amazon Bedrock, deterministic data pipelines and agentic AI.

I'll structure this as an end-to-end implementation that you can build in VS Code, execute locally, deploy to AWS and explain to your project team.

The important point is that this is not simply a chatbot. It combines:
1. Supplier and product data processing.
2. Deterministic savings calculations.
3. AI agents for discovery and savings synthesis.
4. An AI sourcing advisor chatbot.
5. Data retrieval and grounded responses.
6. Authentication, security, monitoring and downloadable reports.
1. What I can extract from your screenshots
Visible in uploaded screenshots
The document appears to be titled Jostens POC SOW Addendum v3 and describes an AI Advisor POC solution architecture.
Architecture area	Components shown
Frontend	Streamlit Sourcing Advisor
Authentication	Amazon Cognito
AI models	Anthropic Claude Sonnet 5.5 and Claude Haiku 5.5
Agent framework	Amazon Bedrock AgentCore
AI security	Amazon Bedrock Guardrails
Deterministic pipeline	AWS Glue, SQL, Amazon S3
Retrieval	Amazon Bedrock Knowledge Bases
Embeddings	Amazon Titan Text Embeddings V2
Vector storage	Amazon S3 Vectors
Security	AWS IAM, AWS KMS
Monitoring	Amazon CloudWatch
Cost visibility	AWS Cost Explorer and budget alerts
The screenshots also describe:
- Claude Sonnet 5.5 powering the A1 Benchmark Discovery agent and A2 Savings & Lever Synthesis agent.
- Claude Haiku 5.5 powering the sourcing advisor chatbot and short explanations.
- Models should not calculate savings or pricing themselves.
- Financial figures should come from the deterministic pipeline.
- The chatbot should retrieve information from POC outputs.
- Guardrails should apply to model calls.
- The POC supports up to ten users.
Important: These are details visible in the screenshots, not confirmation that every component has already been implemented or provisioned in the AWS account.
2. End-to-end architecture
1. User experience

Streamlit Sourcing Advisor + Amazon Cognito
2. Python backend

FastAPI – REST APIs – Authentication – Business logic
A1 – Discovery

Claude Sonnet

Benchmark discovery and sourcing opportunities
A2 – Synthesis

Claude Sonnet

Savings and sourcing lever synthesis
Deterministic pipeline

AWS Glue + SQL

Validations and savings calculations
Advisor chatbot

Claude Haiku

Questions, explanations and summaries
3. AWS data and AI services

Amazon S3 · Bedrock · Knowledge Bases · S3 Vectors
4. Security and operations

IAM · KMS · Guardrails · CloudWatch · Cost Explorer
What each agent does
Agent	Responsibility	Model
A1	Discover benchmark gaps and sourcing levers	Sonnet
A2	Summarize pipeline results and recommend actions	Sonnet
Chatbot	Answer user questions and explain results	Haiku
A critical business rule: Python/SQL calculates the savings; the LLM explains the savings.

For example:
- Current price = $12.50
- Benchmark price = $11.20
- Annual volume = 12,000
- Unit difference = $1.30
- Annual opportunity = $15,600
The calculation is performed by Python, not Claude.
3. Project structure and code
I've prepared a runnable Python project containing the backend, frontend, agents, deterministic pipeline, AWS integration points, sample data, tests and deployment files.
jostens_sourcing_advisor_poc.zip

Complete VS Code starter project · Python · AWS
Created
Download complete project ZIP⁠
The ZIP contains:
File/folder	Purpose
app/main.py	FastAPI REST endpoints
app/config.py	AWS and application configuration
app/agents/orchestrator.py	A1, A2 and chatbot orchestration
app/agents/prompts.py	Agent instructions and guardrails
app/services/bedrock_service.py	Amazon Bedrock integration
app/services/savings.py	Deterministic savings calculation
app/services/pipeline_service.py	Data validation and processing
streamlit_app.py	Sourcing Advisor UI
pipeline/run_pipeline.py	Local pipeline execution
glue/glue_job.py	AWS Glue PySpark job template
sql/	Example Athena SQL
data/	Synthetic supplier/product data
tests/	Unit tests
Dockerfile	Backend container
docker-compose.yml	Local container execution
Validation passed
 The starter project was executed locally. Both included tests passed, and the sample pipeline processed four records.
4. Features to demonstrate in the POC
Feature	What the customer sees
Supplier dashboard	Supplier and product information
Benchmark discovery	Opportunities against benchmark prices
Savings analysis	Annual savings opportunity
Sourcing lever recommendations	Consolidation, negotiation and standardization ideas
AI chatbot	Ask questions about sourcing results
Knowledge retrieval	Answers grounded in approved documents
Downloadable reports	Export analysis as CSV
Authentication	Controlled user access through Cognito
Security	IAM, KMS and Bedrock Guardrails
Monitoring	Application logs and operational metrics
The starter includes working local versions of the deterministic pipeline, API, dashboard and demo agent responses. AWS authentication, production Cognito integration, Knowledge Base provisioning and AgentCore deployment require your AWS environment configuration.
5. How to develop the project in VS Code – step by step
ds31x.tistory.com
Step 1 – Install tools
Install:
1. Python 3.11 or later.
2. VS Code.
3. Python extension in VS Code.
4. AWS CLI v2.
5. Git.
6. Docker Desktop (optional for local container execution).
Step 2 – Open the project
Extract the ZIP and open the project folder in VS Code.

Open Terminal → New Terminal.

For Windows PowerShell:
cd jostens_sourcing_advisor_poc

py -3.11 -m venv .venv

.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip

pip install -r requirements.txt
Step 3 – Configure environment variables
Open .env.example, copy it to .env.

For the first execution:
AWS_REGION=us-east-1

DEMO_MODE=true

DATA_FILE=data/supplier_items.csv

OUTPUT_DIR=outputs

BEDROCK_SONNET_MODEL_ID=

BEDROCK_HAIKU_MODEL_ID=

BEDROCK_GUARDRAIL_ID=

BEDROCK_GUARDRAIL_VERSION=

BEDROCK_KB_ID=

API_BASE_URL=http://localhost:8000
Start with demo mode. You can run the project without AWS credentials.
Step 4 – Execute the backend
Open VS Code Terminal 1:
uvicorn app.main:app --reload --port 8000
Expected API:
http://localhost:8000
Swagger documentation:
http://localhost:8000/docs
You should see these endpoints:
API	Function
GET /health	Health check
POST /analysis/run	Run sourcing analysis
GET /analysis/latest	Retrieve latest analysis
POST /chat	Ask the AI advisor
Step 5 – Execute frontend
Open VS Code Terminal 2:
streamlit run streamlit_app.py
Open:
http://localhost:8501
discuss.streamlit.io
Click Run sourcing analysis.

You should see:
- Number of items analyzed.
- Annual savings opportunity.
- Supplier and product data.
- A1 discovery results.
- A2 synthesis results.
- Downloadable CSV report.
- Chatbot interface.
Step 6 – Test the chatbot
Try these questions:
Which supplier has the highest savings opportunity?

Which product category has the largest benchmark gap?

Explain the savings opportunity.

What sourcing levers can we consider?

Which data points require validation?

Summarize the sourcing analysis for management.
In demo mode, responses are illustrative. For real AI answers, configure Bedrock and the Knowledge Base.
6. How to connect AWS services
8
Here is the implementation mapping.
AWS service	What you implement
Amazon S3	Supplier files, benchmark data, output reports
AWS Glue	ETL and deterministic calculations
Amazon Athena	SQL queries and analysis
Amazon Bedrock	Claude model inference
Bedrock Guardrails	Responsible AI controls
Bedrock Knowledge Bases	Retrieval-augmented generation
S3 Vectors	Vector storage, if selected for the KB
Amazon Cognito	User authentication
IAM	Role-based access
KMS	Encryption
CloudWatch	Application monitoring
Cost Explorer	POC cost visibility
AgentCore	Agent runtime, gateway, memory and observability
Step 7 – Configure AWS CLI
Use your organization's approved AWS account and role.
aws configure sso
aws sso login --profile jostens-dev
aws sts get-caller-identity --profile jostens-dev
Then set:
AWS_PROFILE=jostens-dev
AWS_REGION=your-approved-region
DEMO_MODE=false
Do not create resources in an unapproved account.
Step 8 – Configure Amazon S3
Create private storage with a structure similar to:
jostens-sourcing-poc/
│
├── input/
│   ├── suppliers/
│   ├── products/
│   ├── benchmarks/
│   └── sourcing-documents/
│
├── curated/
│   ├── normalized-data/
│   └── validated-data/
│
├── outputs/
│   ├── benchmark-results/
│   ├── savings-results/
│   └── reports/
│
└── logs/
Enable encryption, block public access and appropriate access policies.
Step 9 – Configure AWS Glue
The project contains:

glue/glue_job.py

This is your PySpark ETL starter.

It performs:
1. Read supplier data from S3.
2. Validate mandatory columns.
3. Convert numeric fields.
4. Calculate unit price gaps.
5. Calculate annual savings opportunity.
6. Write results to S3.
Example:
unit_gap = current_price - benchmark_priceannual_savings = unit_gap * annual_volume
The formula is illustrative and must be approved by the business team before production use.
Step 10 – Configure Amazon Bedrock
Your Python integration uses:
client = boto3.client(    "bedrock-runtime",    region_name="us-east-1")
The project uses the Bedrock Converse API:
response = client.converse(    modelId=model_id,    messages=[        {            "role": "user",            "content": [                {"text": "Analyze the sourcing opportunities"}            ]        }    ],    inferenceConfig={        "maxTokens": 1200,        "temperature": 0.2    })
This is the recommended portable interface for models supporting Converse. Boto3 1.44.18 documentation+1


Set the exact approved model IDs in .env. The model names in your screenshot must be checked against the models actually enabled in your AWS account.
Step 11 – Configure Knowledge Bases
The chatbot should retrieve approved information such as:
- Supplier documentation.
- Sourcing policies.
- Benchmark methodology.
- Product specifications.
- Historical POC reports.
- Approved sourcing recommendations.
Flow:
Documents in S3
      |
      v
Bedrock Knowledge Base
      |
      v
Titan Text Embeddings V2
      |
      v
Vector store
      |
      v
Retrieve relevant documents
      |
      v
Claude Haiku
      |
      v
Chatbot response
Your screenshot specifies S3 Vectors as the proposed vector store. Amazon Bedrock Knowledge Bases can integrate with S3 Vectors. Amazon Simple Storage Service+1

7. Where AgentCore fits
Your document mentions:
- AgentCore Runtime
- AgentCore Gateway
- AgentCore Memory
- AgentCore Browser
Think of AgentCore as the infrastructure layer for running and connecting agents.
Component	Purpose in this POC
Runtime	Host A1, A2 and advisor agents
Gateway	Expose approved APIs and tools
Memory	Maintain conversation context
Browser	Controlled browser-based research, if required
For the initial POC, direct Bedrock Converse calls are sufficient. Later, you can deploy agent endpoints through AgentCore Runtime and expose approved tools through Gateway. Amazon Bedrock AgentCore+2

8. How to analyze the project before writing code
This is particularly important when you receive an existing project without sufficient KT.

Don't start by writing hundreds of lines of Python.

Follow this sequence.
1. Understand the business requirement
   
   Ask what the sourcing advisor should help users accomplish. Identify the supplier, product, benchmark and savings use cases.
2. Understand the existing data
   
   Request sample supplier files, product files, benchmark files and expected outputs.
3. Understand the architecture
   
   Identify which services are already available and which are only proposed.
4. Identify APIs and integrations
   
   Understand the frontend-to-backend API contracts, AWS permissions and data sources.
5. Build the deterministic pipeline first
   
   Validate the data and verify savings calculations against business-approved examples.
6. Build the AI agents
   
   Add discovery, synthesis and chatbot capabilities after deterministic outputs are validated.
7. Test and deploy
   
   Perform unit tests, integration tests, security checks, user acceptance testing and deployment.
9. Questions to ask your Jostens team
These are the questions I would prioritize before treating the starter code as the actual project implementation.
Area	Question
Data	Where are supplier and product datasets stored?
Data	What is the actual CSV/database schema?
Benchmark	Where do benchmark prices originate?
Savings	What is the approved savings calculation?
Agents	What are the exact responsibilities of A1 and A2?
Bedrock	Which model IDs are approved?
Knowledge Base	Has the Knowledge Base already been created?
Vector DB	Is S3 Vectors confirmed or still under discovery?
Security	Is Cognito already configured?
Deployment	Is the target hosting environment ECS Fargate?
Monitoring	What CloudWatch metrics and alerts are required?
Acceptance	What are the expected POC success criteria?
10. Testing and production readiness
Your initial test checklist:
- [ ] Input data validation.
- [ ] Missing supplier/product fields.
- [ ] Duplicate SKU handling.
- [ ] Invalid benchmark prices.
- [ ] Savings calculation accuracy.
- [ ] A1 response quality.
- [ ] A2 financial-value consistency.
- [ ] Chatbot retrieval accuracy.
- [ ] Guardrail testing.
- [ ] Cognito authentication.
- [ ] IAM permissions.
- [ ] S3 encryption.
- [ ] CloudWatch monitoring.
- [ ] Cost and token usage tracking.
- [ ] Human approval before sourcing decisions.
11. How to explain the project in a team meeting
You can use this explanation:
Jostens – AI Sourcing Advisor POC: Technical Implementation Approach
The proposed solution uses Python, Streamlit, FastAPI and AWS services to build an AI-powered sourcing advisor.

The architecture has three major processing areas:

1. Deterministic data pipeline

AWS Glue, SQL and Amazon S3 process supplier, product and benchmark data. This layer validates and normalizes the data and calculates savings opportunities using approved business rules.

2. Agentic AI layer

Amazon Bedrock powers two primary agents:
- A1 Benchmark Discovery: identifies potential sourcing opportunities and relevant sourcing levers.
- A2 Savings and Lever Synthesis: summarizes deterministic results and provides recommendations for human review.
Claude Haiku powers the sourcing advisor chatbot and short explanations.

3. User experience and governance

Streamlit provides the dashboard and chatbot interface. FastAPI handles backend APIs. Amazon Cognito supports authentication, while IAM, KMS and Bedrock Guardrails provide security controls. CloudWatch supports application monitoring.

The implementation will be developed incrementally:
1. Understand source datasets and business rules.
2. Build and validate the deterministic pipeline.
3. Implement A1 and A2 agents.
4. Integrate the chatbot and Knowledge Base.
5. Develop the dashboard and downloadable reports.
6. Implement security, testing and AWS deployment.
All savings and pricing calculations remain in the deterministic pipeline. AI agents explain and summarize the results rather than generating financial figures.

The final POC will be evaluated based on data accuracy, recommendation quality, retrieval accuracy, security, usability and operational cost.
12. What is included versus what remains
Deliverable	Status
Python project structure	Included
FastAPI backend	Included
Streamlit frontend	Included
Deterministic savings pipeline	Included
A1/A2 agent orchestration	Included
Bedrock integration code	Included
Glue PySpark template	Included
Sample data and tests	Included
Actual Jostens data integration	Needs KT
Cognito production authentication	Needs AWS setup
Bedrock Knowledge Base provisioning	Needs AWS setup
AgentCore deployment	Needs AWS setup
Production CI/CD and infrastructure	Next phase
My recommendation: First get the local POC running in VS Code. Then ask your team for the actual supplier dataset, benchmark calculation rules, AWS account/region and approved Bedrock model IDs. Those four inputs will let us convert this starter into a much closer implementation of the actual Jostens project rather than inventing business requirements.

The next most useful step is to obtain one sample supplier CSV and one expected savings output from your team; then the pipeline can be aligned to the real business logic.
genai backend and get data from snowflake give me steps to work
GenAI Backend with Snowflake + AWS Bedrock – End-to-End Implementation
Let's build the backend step by step using Python, FastAPI, Snowflake and Amazon Bedrock.

The main objective is:
- Fetch real supplier and product data from Snowflake.
- Process the data using Python.
- Send relevant information to Amazon Bedrock.
- Use Claude to understand questions and generate answers.
- Return results through REST APIs.
- Connect the backend to a Streamlit or React frontend.
One important distinction: your earlier Jostens architecture screenshots show S3, Glue, Bedrock and Knowledge Bases. They do not show Snowflake. The following is a Snowflake-based backend implementation, assuming your project team has approved Snowflake as the data source.
1. Architecture
Customer / Frontend

Streamlit or React dashboard

AI chatbot · Supplier dashboard · Product search
Python FastAPI Backend

REST APIs · Authentication · Business logic
Snowflake

Supplier data

Product data

Inventory data

Sales data
Amazon Bedrock

Claude LLM

Agentic AI

Question answering
GenAI response layer

Context + business rules + AI-generated response
AWS Deployment

ECS Fargate · IAM · Secrets Manager · CloudWatch
How the request works
Example customer question:

"What is the current inventory of bags?"
1. Customer sends a question.
2. FastAPI receives it.
3. Backend identifies that inventory data is required.
4. Python queries Snowflake.
5. Snowflake returns inventory records.
6. Python prepares the results.
7. Amazon Bedrock Claude generates a natural-language explanation.
8. FastAPI returns the response to the frontend.
Important: Snowflake provides the factual business data. Claude explains it. Do not allow the LLM to invent inventory quantities or prices.
2. Create the VS Code project structure
Create a folder called supplier-genai-backend.
supplier-genai-backend/
│
├── app/
│   ├── main.py
│   ├── config.py
│   │
│   ├── api/
│   │   ├── chat.py
│   │   ├── suppliers.py
│   │   └── products.py
│   │
│   ├── database/
│   │   └── snowflake_connection.py
│   │
│   ├── repositories/
│   │   ├── supplier_repository.py
│   │   └── product_repository.py
│   │
│   ├── services/
│   │   ├── bedrock_service.py
│   │   ├── chat_service.py
│   │   └── business_service.py
│   │
│   ├── agents/
│   │   ├── orchestrator.py
│   │   └── prompts.py
│   │
│   └── schemas/
│       └── chat_schema.py
│
├── tests/
│   ├── test_snowflake.py
│   └── test_chat.py
│
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
├── Dockerfile
└── README.md
Responsibility of each layer
Layer	Responsibility
API	Receives customer requests
Database	Connects to Snowflake
Repository	Executes approved SQL queries
Services	Business logic and LLM calls
Agents	Agent orchestration
Schemas	Request/response validation
Tests	Verify functionality
This separation makes it easier to maintain and test the backend.
3. Install Python dependencies
Open VS Code terminal.
mkdir supplier-genai-backend
cd supplier-genai-backend

py -3.11 -m venv .venv

.\.venv\Scripts\Activate.ps1
Create requirements.txt:

fastapi
uvicorn[standard]
snowflake-connector-python
boto3
python-dotenv
pydantic
pydantic-settings
pytest
httpx

Install:
pip install -r requirements.txt
Snowflake's official Python connector supports SQL execution and fetching query results directly into Python. Snowflake Documentation+1

4. Configure Snowflake connection
First, request these details from your Snowflake administrator:
Required information	Example
Account identifier	Your Snowflake account
Username	Approved service user
Password/authentication	Approved authentication method
Warehouse	COMPUTE_WH
Database	SUPPLIER_DB
Schema	INVENTORY
Role	SUPPLIER_READ_ROLE
Do not assume these example database names exist in your environment.

Create .env:
SNOWFLAKE_ACCOUNT=your_account_identifier
SNOWFLAKE_USER=your_service_user
SNOWFLAKE_PASSWORD=your_password
SNOWFLAKE_WAREHOUSE=COMPUTE_WH
SNOWFLAKE_DATABASE=SUPPLIER_DB
SNOWFLAKE_SCHEMA=INVENTORY
SNOWFLAKE_ROLE=SUPPLIER_READ_ROLE

AWS_REGION=us-east-1
BEDROCK_MODEL_ID=your_approved_model_id
For local development, environment variables are acceptable with a test account. For AWS deployment, use AWS Secrets Manager or an approved identity-based authentication method. Never commit .env to GitHub.
4.1 Create app/config.py
from pydantic_settings import BaseSettings, SettingsConfigDictclass Settings(BaseSettings):    snowflake_account: str    snowflake_user: str    snowflake_password: str    snowflake_warehouse: str    snowflake_database: str    snowflake_schema: str    snowflake_role: str    aws_region: str = "us-east-1"    bedrock_model_id: str    model_config = SettingsConfigDict(        env_file=".env",        extra="ignore"    )settings = Settings()
4.2 Create app/database/snowflake_connection.py
import snowflake.connectorfrom app.config import settingsdef get_snowflake_connection():    connection = snowflake.connector.connect(        account=settings.snowflake_account,        user=settings.snowflake_user,        password=settings.snowflake_password,        warehouse=settings.snowflake_warehouse,        database=settings.snowflake_database,        schema=settings.snowflake_schema,        role=settings.snowflake_role,        login_timeout=30,        network_timeout=60    )    return connection
This is the basic password-authentication example. Use the authentication method approved by your organization; production may use key-pair authentication or workload identity.
4.3 Test Snowflake connectivity
Create tests/test_snowflake.py or a temporary check_connection.py:
from app.database.snowflake_connection import (    get_snowflake_connection)def main():    conn = get_snowflake_connection()    try:        cursor = conn.cursor()        cursor.execute("""            SELECT CURRENT_USER(),                   CURRENT_DATABASE(),                   CURRENT_SCHEMA(),                   CURRENT_WAREHOUSE()        """)        print(cursor.fetchone())    finally:        conn.close()if __name__ == "__main__":    main()
Run:
python check_connection.py
Expected result
You should see your Snowflake username, database, schema and warehouse.
5. Fetch supplier and product data from Snowflake
This is the most important backend functionality.

First identify the real tables:
SHOW TABLES IN SCHEMA SUPPLIER_DB.INVENTORY;
Inspect the columns:
DESC TABLE SUPPLIER_DB.INVENTORY.SUPPLIERS;

DESC TABLE SUPPLIER_DB.INVENTORY.PRODUCTS;
Example SQL for supplier data:
SELECT
    SUPPLIER_ID,
    SUPPLIER_NAME,
    CATEGORY,
    STATUS
FROM SUPPLIER_DB.INVENTORY.SUPPLIERS
LIMIT 100;
Example SQL for products:
SELECT
    PRODUCT_ID,
    PRODUCT_NAME,
    CATEGORY,
    PRICE,
    STOCK_QUANTITY
FROM SUPPLIER_DB.INVENTORY.PRODUCTS
LIMIT 100;
These are example schemas; replace them with the actual Snowflake tables and columns.
5.1 Supplier repository
Create app/repositories/supplier_repository.py.
from app.database.snowflake_connection import (    get_snowflake_connection)def get_all_suppliers():    conn = get_snowflake_connection()    try:        cursor = conn.cursor()        query = """            SELECT                SUPPLIER_ID,                SUPPLIER_NAME,                CATEGORY,                STATUS            FROM SUPPLIERS            LIMIT 100        """        cursor.execute(query)        columns = [            column[0] for column in cursor.description        ]        rows = cursor.fetchall()        return [            dict(zip(columns, row))            for row in rows        ]
5.2 Product repository
Create app/repositories/product_repository.py.
from app.database.snowflake_connection import (    get_snowflake_connection)def get_all_products():    conn = get_snowflake_connection()    try:        cursor = conn.cursor()        query = """            SELECT                PRODUCT_ID,                PRODUCT_NAME,                CATEGORY,                PRICE,                STOCK_QUANTITY            FROM PRODUCTS            LIMIT 100        """        cursor.execute(query)        columns = [            column[0] for column in cursor.description        ]        return [            dict(zip(columns, row))            for row in cursor.fetchall()        ]    finally:
The repository uses fixed SQL rather than accepting SQL from the customer. This is important for security.
6. Connect Amazon Bedrock to the backend
aws.amazon.com
Now the backend has access to Snowflake data. The next job is to make that data understandable to the LLM.

Create app/services/bedrock_service.py.
import boto3from app.config import settingsbedrock = boto3.client(    "bedrock-runtime",    region_name=settings.aws_region)def generate_answer(question: str, context: str):    prompt = f"""    You are a supplier business AI assistant.    Answer using only the business data provided below.    If the answer is not available, say that    the information is not available.    Business data:    {context}    Customer question:    {question}    Provide a clear and concise answer.    """    response = bedrock.converse(        modelId=settings.bedrock_model_id,        messages=[            {                "role": "user",
The Bedrock Converse API supports conversational model interactions using a consistent interface for supported models. The calling AWS identity needs the appropriate bedrock:InvokeModel permission. Amazon Bedrock

7. Build the GenAI business logic
Now create app/services/chat_service.py.

This file connects the two main systems:
- Snowflake retrieves the data.
- Bedrock generates the explanation.
import jsonfrom app.repositories.supplier_repository import (    get_all_suppliers)from app.repositories.product_repository import (    get_all_products)from app.services.bedrock_service import (    generate_answer)def answer_business_question(question: str):    question_lower = question.lower()    if "supplier" in question_lower:        data = get_all_suppliers()        data_type = "Supplier records"    elif any(word in question_lower for word in [        "product", "inventory", "stock", "bag", "book"    ]):        data = get_all_products()        data_type = "Product and inventory records"    else:        return (            "I can currently answer supplier, product "            "and inventory questions. Please clarify."        )
This is a simple intent-routing POC. As the project grows, implement a proper intent classifier, business-specific query tools, and an agent orchestrator.

For production, also:
- Restrict results by the authenticated user's permissions.
- Apply pagination and maximum row limits.
- Mask sensitive fields.
- Add query timeouts and audit logging.
- Avoid sending unnecessary customer or supplier information to the LLM.
8. Create the chatbot API
Create app/api/chat.py.
from fastapi import APIRouter, HTTPExceptionfrom pydantic import BaseModel, Fieldfrom app.services.chat_service import (    answer_business_question)router = APIRouter()class ChatRequest(BaseModel):    question: str = Field(        min_length=2,        max_length=1000    )class ChatResponse(BaseModel):    answer: str@router.post("/chat", response_model=ChatResponse)def chat(request: ChatRequest):    try:        answer = answer_business_question(            request.question        )        return ChatResponse(answer=answer)    except Exception:        # Log the exception securely on the server.        raise HTTPException(            status_code=500,
9. Create the main FastAPI application
Create app/main.py.
from fastapi import FastAPIfrom app.api.chat import router as chat_routerfrom app.repositories.supplier_repository import (    get_all_suppliers)from app.repositories.product_repository import (    get_all_products)app = FastAPI(    title="Supplier GenAI Backend",    version="1.0.0")@app.get("/health")def health():    return {"status": "healthy"}@app.get("/suppliers")def suppliers():    return {"suppliers": get_all_suppliers()}@app.get("/products")def products():    return {"products": get_all_products()}app.include_router(    chat_router,
10. Run and test the backend
Start the server:
uvicorn app.main:app --reload --port 8000
Open the Swagger interface:
Open local FastAPI Swagger documentationdeveloperfastlane.com
You should see:
Endpoint	Purpose
GET /health	Backend health
GET /suppliers	Get Snowflake supplier data
GET /products	Get Snowflake product data
POST /api/v1/chat	GenAI chatbot
Test the chatbot with:
{
  "question": "Show me the current inventory of bags"
}
Another question:
{
  "question": "Which suppliers are available?"
}
Expected processing:
Customer question

"Show me the current inventory of bags"
1
FastAPI receives question
2
Intent routing selects product query
3
Snowflake retrieves records
4
Python prepares data context
5
Bedrock Claude generates explanation
6
FastAPI returns response
11. Deploy the GenAI backend on AWS
9
For your POC, I recommend AWS ECS Fargate.
AWS service	Implementation
ECS Fargate	Run FastAPI containers
ECR	Store Docker images
IAM Task Role	Access AWS services
Secrets Manager	Store Snowflake credentials
Bedrock	Claude inference
CloudWatch	Logs and monitoring
ALB	Expose backend APIs securely
Cognito	Customer authentication
VPC	Network connectivity
Deployment sequence
1. Create a Dockerfile.
2. Build the FastAPI Docker image.
3. Push image to Amazon ECR.
4. Configure ECS cluster.
5. Create ECS task definition.
6. Configure Secrets Manager.
7. Configure task IAM role.
8. Verify outbound connectivity to Snowflake.
9. Configure Bedrock model permissions.
10. Deploy ECS service.
11. Configure Application Load Balancer.
12. Verify APIs and CloudWatch logs.
Important Snowflake networking consideration: Your ECS tasks must be able to reach your Snowflake account endpoint. Coordinate firewall allowlisting or private connectivity with the Snowflake and AWS platform teams. Do not expose database credentials in Docker images.
12. Add Agentic AI capabilities
Once the basic backend works, you can extend it.
Proposed multi-agent workflow
Customer question
Supervisor / Orchestrator Agent

Understands user intent
Supplier Agent

Retrieves supplier details
Inventory Agent

Retrieves stock information
Analytics Agent

Calculates business metrics
Advisor Agent

Explains results
Final response to customer
For the first POC, use simple Python orchestration. Introduce LangGraph or Amazon Bedrock AgentCore when you need multi-step workflows, tool selection, state management and human approval.
13. Your 7-day development plan
Day	Work	Deliverable
1	VS Code setup, understand Snowflake schema	Connection working
2	Build Snowflake repositories	Supplier/product APIs
3	Develop FastAPI backend	REST APIs working
4	Integrate Bedrock Claude	AI chatbot working
5	Implement business logic and agents	GenAI workflows
6	Docker, ECR and ECS	AWS deployment
7	Testing, security and monitoring	POC demonstration
14. What you should understand before starting
These are the key technical concepts you should be comfortable explaining:
- Python: functions, classes, exception handling, modules.
- FastAPI: REST APIs, GET, POST, request and response models.
- Snowflake: account, warehouse, database, schema, tables and SQL.
- AWS: IAM, S3, Bedrock, ECS, ECR and Secrets Manager.
- GenAI: prompts, tokens, temperature, context windows and hallucinations.
- RAG: embeddings, vector search, retrieval and grounded responses.
- Agentic AI: tools, agents, orchestration and human approval.
- Docker: Dockerfile, image, container and deployment.
15. I need one important detail to make this your actual project implementation
You mentioned Snowflake and GenAI backend. I need to understand which business data is stored in your Snowflake environment.
Confirm your project details

1. What data do you need from Snowflake?
Supplier, bags and books inventory
Jostens sourcing and benchmark data
Customer, order and product data
Other business data
2. What Snowflake access do you have?
Account and credentials available
Only database/table names
Waiting for access
3. Which frontend?
Streamlit
React
Both
4. What do you want to build first?
Complete backend with working code
Snowflake connection and data retrieval
Bedrock GenAI chatbot
Full AWS deployment
Submit project details
My recommendation: First make Snowflake connectivity work, retrieve actual records through Python, and expose them through FastAPI. Then connect Bedrock. This gives you a working backend foundation before introducing Agentic AI.# awsbedrock
clade
