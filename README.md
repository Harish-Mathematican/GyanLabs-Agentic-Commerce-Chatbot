# Shop assistant chatbot

A customer asks a question in plain English. The app decides what kind of question it is and sends it to the right part: product search, order status, shop policy or small talk.

> **This is a practice project.** The shop, products, orders and people are made up.

<img src="assets/architecture_diagram.png" alt="A question goes to product search, order tracking, policy answers or small talk" width="90%">

## How it works

| Part | What it does | How |
|---|---|---|
| Router | Picks one of four routes | Keyword rules |
| Product search | Turns a question into SQL | Rules, or a Groq model if you add a key |
| Policy answers | Finds the closest FAQ | Word-based vector search |
| Order tracking | Looks up an order number | SQL, without showing customer details |
| Small talk | Greets and explains | Fixed replies |

It runs offline with no key.

## Run it on Linux

```bash
git clone https://github.com/Harish-Mathematican/GyanLabs-Agentic-Commerce-Chatbot.git
cd GyanLabs-Agentic-Commerce-Chatbot
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Open http://localhost:8501. On Ubuntu, if the `venv` line fails, run `sudo apt install python3-venv` first. macOS uses the same commands. On Windows, use `python` and `.venv\Scripts\activate`.

To run the API instead, use `python3 api.py` and open http://localhost:8001/docs.

Try these questions:

- `Show developer workstations under 10000 USD`
- `What is the warranty on GPU servers?`
- `Track status of order GL-ORD-8821`

## Optional: use a Groq model for product search

```bash
cp .env.example .env
```

Then put your key after `GROQ_API_KEY=` in `.env`. Never commit that file.

## Tests

```bash
python3 -m pytest tests -v
```

They check, among other things, that text typed by a user is never run as SQL, that queries cannot change the database, and that order tracking does not show names or emails.

## Limits

- The router uses keywords, so unusual wording can go to the wrong part.
- There is no sign-in. A real shop must check who is asking before showing an order.

## License

[MIT](LICENSE)
