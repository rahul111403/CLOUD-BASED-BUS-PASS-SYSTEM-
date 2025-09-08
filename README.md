from flask import Flask, request, jsonify
import uuid
from datetime import datetime

app = Flask(__name__)

# Simulated Database
tickets = {}
buses = {
    "B1": {"route": "CityA - CityB", "price": 100, "capacity": 3, "booked": 0},
    "B2": {"route": "CityC - CityD", "price": 150, "capacity": 2, "booked": 0}
}

# Issue new ticket
@app.route('/book', methods=['POST'])
def book_ticket():
    data = request.json
    bus_id = data.get("bus_id")
    passenger_name = data.get("passenger_name")

    if bus_id not in buses:
        return jsonify({"error": "Invalid Bus ID"}), 400

    bus = buses[bus_id]
    if bus["booked"] >= bus["capacity"]:
        return jsonify({"error": "Bus is full"}), 400

    # Generate secure ticket ID
    ticket_id = str(uuid.uuid4())
    ticket = {
        "ticket_id": ticket_id,
        "bus_id": bus_id,
        "passenger": passenger_name,
        "route": bus["route"],
        "price": bus["price"],
        "issued_at": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    }

    tickets[ticket_id] = ticket
    bus["booked"] += 1

    return jsonify({"message": "Ticket booked successfully", "ticket": ticket})


# Verify ticket
@app.route('/verify/<ticket_id>', methods=['GET'])
def verify_ticket(ticket_id):
    if ticket_id in tickets:
        return jsonify({"status": "Valid Ticket", "ticket": tickets[ticket_id]})
    return jsonify({"status": "Invalid or Fake Ticket"}), 404


# View all tickets
@app.route('/tickets', methods=['GET'])
def get_all_tickets():
    return jsonify(list(tickets.values()))


# Cancel ticket
@app.route('/cancel/<ticket_id>', methods=['DELETE'])
def cancel_ticket(ticket_id):
    if ticket_id in tickets:
        bus_id = tickets[ticket_id]["bus_id"]
        buses[bus_id]["booked"] -= 1
        del tickets[ticket_id]
        return jsonify({"message": "Ticket canceled successfully"})
    return jsonify({"error": "Ticket not found"}), 404


if __name__ == "__main__":
    app.run(debug=True)
