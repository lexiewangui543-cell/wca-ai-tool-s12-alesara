Study Buddy – Season 12
Group: Alesara
Course: WeCanAcademy Artificial Intelligence – Season 12
AI Provider: OpenAI
Programming Language: Python
1. What the the tool does
Study Buddy is a Python-based learning assistant that helps students revise academic topics.
The application uses OpenAI to generate questions, evaluate students' answers, provide feedback, and identify areas that require further revision. It also maintains conversation context and supports saved learning sessions.

2. Installation and Setup
 Clone the Repository
git clone https://github.com/lexiewangui543-cell/wca-ai-tool-s12-alesara.git
Navigate to the project directory:
cd wca-ai-tool-s12-alesara
 Create a Virtual Environment
python -m venv venv
Activate it on Windows:
.\venv\Scripts\Activate.ps1
 Install Dependencies
pip install -r requirements.txt

3. OpenAI API Key Configuration
1.	Visit OpenAI Platform.
2.	Create an API key.
3.	Create a .env file in the project's root directory.
4.	Add the API key using the environment variable name expected by the application.
Security: The .env file must be included in .gitignore.

4. Running the Application
Run the following command:
python main.py
The application starts, and students can follow the terminal instructions to begin their learning sessions.
5. Running Tests
Run the project's unit tests using:
python -m unittest discover -s tests
6. Group Members and Contributions
Group Name: Alesara
The project was developed collaboratively by the following four members:
Member
Samuel Mwangi
Rachael Wangui
Alexia Wangui
Dasale Ragasa Ebisa


