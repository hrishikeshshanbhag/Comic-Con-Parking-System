# 🚗 Multi-Zone Event Parking System - ER Diagram

## 📌 Overview

This project represents the database design for a **multi-zone parking system** used in large-scale events like Comic-Con India.

The system is designed to handle:

* Multiple vehicle types (cars, bikes, EVs, etc.)
* Parking zones and levels
* Reserved parking categories (VIP, staff, exhibitors, etc.)
* Parking sessions (entry & exit tracking)
* Ticket generation
* Payment tracking

---

## 🧠 Problem Understanding

The parking system must support:

* Multiple vehicle entries across different days
* Spot allocation based on availability and category
* Reserved parking spots for special access groups
* Tracking of entry and exit timestamps
* Payment calculation per parking session
* Real-time parking availability

---

## 🏗️ Entities Designed

### 1. Vehicle & Ownership

* `vehicles`
* `vehicle_types`
* `person`

### 2. Parking Structure

* `zones`
* `levels`
* `spot`
* `reserved_spot_type`

### 3. Parking Flow

* `ticket`
* `session`

### 4. Payment

* `payments`

---

## 🔗 Relationships

* One **vehicle** can have multiple **tickets**
* One **ticket** is linked to one **session**
* One **session** is linked to one **parking spot**
* One **spot** belongs to a **level**, which belongs to a **zone**
* One **session** has one **payment**
* One **person** can own multiple vehicles

---
## erasor file code
<pre>
  vehicles[icon:car]{
  id serial primary key
  no_plate varchar(10) unique not null
  owner_id int fk
  vechile_type_id int fk

}

vehicle_reserved_types[icon:bus]{
  id serial primary key
  type varchar(10)
}

person[icon:user]{
  id serial primary key
  name varchar(20) not null

  created_at timestamps
  updated_at timestamps
}


zones[icon:block]{
  id serial primary key

  created_at timestamps
}
levels[icon:triangle]{
  id serial primary key
  zone_id int fk not null

  created_at timestamps
}
spot[icon:circle]{
  id serial primary key
  is_available boolean
  reserved_spot_id int fk
  level_id int fk not null
  created_at timestamps
  reserved_at timestamps
}
reserved_spot_type[icon:search]{
  id serial primary key
  reserved_to varchar(10)
}
ticket[icon:ticket]{
  id serial primary key
  vehicle_id int fk

  created_at timestamps
  valid_till timestamps
}
session[icon:paper-plane]{
  id serial primary key
  spot_id int fk
  entered timestamps
  exit timestamps
  start_time timestamps
  end_time timestamps
  ticket_id int fk
}
payments[icon:money]{
  id serial primary key
  payment_method enum(upi,cash,nofee)
  status enum(paid,pending)
  session_id int fk
  payed_by int fk
  amount int
  payment_at timestamps
}

// relations
person.id < vehicles.owner_id
zones.id < levels.zone_id
levels.id < spot.level_id

spot.id < session.spot_id
session.id - payments.session_id
person.id < payments.payed_by
ticket.vehicle_id < vehicles.id
ticket.id < session.ticket_id
vehicle_types.id < vehicles.vechile_type_id
reserved_spot_type.id < spot.reserved_spot_id

</pre>

<img src="./car-parking-er-diagram.png" alt="er diagram">

## 👨‍💻 Author

Hrishikesh Shanbhag
