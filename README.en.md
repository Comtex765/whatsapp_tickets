[Español](readme.md) | English

# WHATSAPP_TICKETS

**WHATSAPP_TICKETS** is an automated WhatsApp assistant that handles the whole ticket booking and payment flow. It is built with **FastAPI**, with a modular architecture and conversational logic based on **phases** and **states**, and it integrates with the **WhatsApp Cloud API**.

---

## What does it do?

- Registers new users automatically from WhatsApp.
- Manages ticket bookings in a conversational flow.
- Lets users pay from the same conversation.
- Tracks active sessions per WhatsApp number.
- Resets the session automatically after a configurable period of inactivity.

---

## How does it work?

The system uses a **phase and state architecture**, behaving like a structured chatbot:

- **Phases** represent where the user currently is in the flow, such as `registro`, `reserva` or `pago` (registration, booking, payment).
- **States** are the specific steps inside a phase, such as `esperando_cedula` or `confirmando_pago` (waiting for the ID number, confirming the payment).

Every message from the user is processed according to the current phase and state, which lets the bot guide them step by step.

---

## Project structure

```
WHATSAPP_TICKETS/
├── app/
│   ├── core/                         # Main business logic
│   │   ├── factory/                  # Factory that picks the right handler for each phase
│   │   │   └── handler_factory.py
│   │   ├── handlers/                 # Logic for each phase (start, registration, booking, payment)
│   │   │   ├── inicio_handler.py
│   │   │   ├── pago_handler.py
│   │   │   ├── registro_handler.py
│   │   │   └── reserva_handler.py
│   │   └── states/                   # Sub-states for each phase, used to guide the conversation
│   │       ├── inicio.py
│   │       ├── pago.py
│   │       ├── registro.py
│   │       ├── reserva.py
│   │       └── inactividad.py        # Logic for handling inactive sessions
│   │
│   ├── routes/                       # API routes (FastAPI)
│   │   ├── __init__.py
│   │   ├── transferencia.py          # Endpoint for testing transfers
│   │   └── webhook.py                # Webhook that receives messages from WhatsApp
│   │
│   ├── utils/                        # Helpers
│   │   ├── constantes/               # Constants such as states, IDs and messages
│   │   │   ├── estados.py
│   │   │   ├── id_interactivos.py
│   │   │   └── mensajes.py
│   │   └── whatsapp/                 # Sending and receiving WhatsApp messages
│   │       ├── responses.py
│   │       ├── sender.py
│   │       ├── requests.py
│   │       ├── session.py            # User session management
│   │       └── validaciones.py       # Validation of user input
│   │
│   ├── config.py                     # General settings
│   ├── database.py                   # Database connection
│   ├── main.py                       # Application entry point
│   └── models.py                     # Data models
```

---

## Author

Developed by **Fernando Novillo**, software engineer from the Escuela Superior Politécnica de Chimborazo (ESPOCH).
GitHub: [Comtex765](https://github.com/Comtex765)
