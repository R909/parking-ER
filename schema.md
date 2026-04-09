# 🚗 Comic-Con Event Parking System ERD

title Comic-Con Parking System
VEHICLE_CATEGORY {
  id category_id int(pk)
  category_name varchar
  description varchar
  created_at datetime
  updated_at datetime
}

ACCESS_CATEGORY {
  access_category_id int(pk)
  category_name varchar
  description varchar
  created_at datetime
  updated_at datetime
}

VEHICLE {
  vehicle_id int(pk)
  license_plate varchar
  owner_name varchar
  owner_contact varchar
  category_id int(fk)
  access_category_id int(fk)
  created_at datetime
  created_at datetime
  updated_at datetime
}

PARKING_ZONE {
  zone_id int(pk)
  zone_name varchar
  description varchar
  created_at datetime
  updated_at datetime
}

PARKING_LEVEL {
  level_id int(pk)
  zone_id int(fk)
  level_name varchar
  level_number int
}

SPOT_CATEGORY {
  spot_category_id int(pk)
  category_name varchar
  description varchar
  supported_vehicle_category_id int(fk)
  is_reserved boolean
  is_enabled boolean
}

PARKING_SPOT {
  spot_id int(pk)
  spot_code varchar
  level_id int(FK)
  spot_category_id int(fk)
  status varchar
  is_active boolean
  created_at datetime
  updated_at datetime
}

PARKING_TICKET {
  ticket_id int(pk)
  ticket_number varchar
  issued_at datetime
  ticket_status varchar
  created_at datetime
  updated_at datetime
}

PARKING_SESSION {
  session_id int(pk)
  ticket_id int(fk)
  vehicle_id int(fk)
  spot_id int(fk)
  reserved_access_category_id int(fk)
  entry_time datetime
  exit_time datetime
  session_status varchar
  duration_minutes int
  fee_amount int 
  created_at datetime
  updated_at datetime
}

PAYMENT {
  payment_id int(pk)
  session_id int(fk)
  amount int
  payment_mode varchar
  payment_status Enum('pending','complete','refund')
  paid_at datetime
  created_at datetime
  updated_at datetime
}


VEHICLE_CATEGORY.id < VEHICLE.category_id
ACCESS_CATEGORY.access_category_id  < VEHICLE.category_id

PARKING_ZONE.zone_id < PARKING_LEVEL.zone_id
PARKING_LEVEL.level_id < PARKING_SPOT.level_id

SPOT_CATEGORY.spot_category_id < PARKING_SPOT.spot_id

VEHICLE.vehicle_id < PARKING_SESSION.vehicle_id

PARKING_TICKET.ticket_id < PARKING_SESSION.ticket_id

PARKING_SPOT.spot_id < PARKING_SESSION.spot_id

PARKING_SESSION.session_id < PAYMENT.session_id


