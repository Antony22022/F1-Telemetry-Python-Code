import socket

from f1_2020_telemetry.packets import (
    unpack_udp_packet,
    PacketSessionData_V1,
    PacketParticipantsData_V1,
    PacketLapData_V1,
    PacketCarTelemetryData_V1
)

# ==========================================
# LOOKUP TABLES
# ==========================================

TRACKS = {
    0: "Melbourne",
    1: "Paul Ricard",
    2: "Shanghai",
    3: "Bahrain",
    4: "Catalunya",
    5: "Monaco",
    6: "Montreal",
    7: "Silverstone",
    8: "Hockenheim",
    9: "Hungaroring",
    10: "Spa",
    11: "Monza",
    12: "Singapore",
    13: "Suzuka",
    14: "Abu Dhabi",
    15: "Texas",
    16: "Brazil",
    17: "Austria",
    18: "Sochi",
    19: "Mexico",
    20: "Baku",
    21: "Sakhir Short",
    22: "Silverstone Short",
    23: "Texas Short",
    24: "Suzuka Short",
    25: "Hanoi",
    26: "Zandvoort"
}

SESSIONS = {
    0: "Unknown",
    1: "Practice 1",
    2: "Practice 2",
    3: "Practice 3",
    4: "Short Practice",
    5: "Qualifying 1",
    6: "Qualifying 2",
    7: "Qualifying 3",
    8: "Short Qualifying",
    9: "One Shot Qualifying",
    10: "Race",
    11: "Race 2",
    12: "Time Trial"
}

# ==========================================
# GLOBAL STATE
# ==========================================

track_name = "Unknown"
session_name = "Unknown"

drivers = {}

race_fastest_lap = {
    "driver": None,
    "time": 999999
}

race_top_speed = {
    "driver": None,
    "speed": 0
}

# ==========================================
# UDP LISTENER
# ==========================================

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("0.0.0.0", 20777))

print("Telemetry Engine Started...")
print()

while True:

    data, _ = sock.recvfrom(2048)

    packet = unpack_udp_packet(data)

    # ======================================
    # SESSION
    # ======================================

    if isinstance(packet, PacketSessionData_V1):

        track_name = TRACKS.get(
            packet.trackId,
            f"Track-{packet.trackId}"
        )

        session_name = SESSIONS.get(
            packet.sessionType,
            f"Session-{packet.sessionType}"
        )

    # ======================================
    # PARTICIPANTS
    # ======================================

    elif isinstance(packet, PacketParticipantsData_V1):

        for idx in range(packet.numActiveCars):

            p = packet.participants[idx]

            name = bytes(p.name).decode(
                "utf-8",
                errors="ignore"
            ).replace("\x00", "")

            if idx not in drivers:

                drivers[idx] = {
                    "name": name,
                    "position": 0,
                    "current_lap": 0,
                    "last_lap_time": 0,
                    "best_lap_time": 999999,
                    "lap_top_speed": 0,
                    "race_top_speed": 0
                }

    # ======================================
    # TELEMETRY
    # ======================================

    elif isinstance(packet, PacketCarTelemetryData_V1):

        for idx in drivers:

            speed = packet.carTelemetryData[idx].speed

            if speed > drivers[idx]["lap_top_speed"]:
                drivers[idx]["lap_top_speed"] = speed

            if speed > drivers[idx]["race_top_speed"]:
                drivers[idx]["race_top_speed"] = speed

            if speed > race_top_speed["speed"]:

                race_top_speed["speed"] = speed
                race_top_speed["driver"] = drivers[idx]["name"]

    # ======================================
    # LAP DATA
    # ======================================

    elif isinstance(packet, PacketLapData_V1):

        for idx in drivers:

            lap = packet.lapData[idx]

            old_lap = drivers[idx]["current_lap"]

            drivers[idx]["position"] = lap.carPosition
            drivers[idx]["current_lap"] = lap.currentLapNum
            drivers[idx]["last_lap_time"] = lap.lastLapTime

            if lap.lastLapTime > 0:

                if lap.lastLapTime < drivers[idx]["best_lap_time"]:

                    drivers[idx]["best_lap_time"] = lap.lastLapTime

                if lap.lastLapTime < race_fastest_lap["time"]:

                    race_fastest_lap["time"] = lap.lastLapTime
                    race_fastest_lap["driver"] = drivers[idx]["name"]

            # ==================================
            # LAP COMPLETED EVENT
            # ==================================

            if old_lap > 0 and lap.currentLapNum > old_lap:

                print()
                print("=" * 60)

                print(f"TRACK      : {track_name}")
                print(f"SESSION    : {session_name}")

                print()

                print(f"DRIVER     : {drivers[idx]['name']}")
                print(f"POSITION   : P{lap.carPosition}")

                print(f"LAP        : {old_lap}")

                mins = int(lap.lastLapTime // 60)
                secs = lap.lastLapTime % 60

                print(
                    f"LAP TIME   : {mins}:{secs:06.3f}"
                )

                print(
                    f"TOP SPEED  : {drivers[idx]['lap_top_speed']} km/h"
                )

                print()

                print(
                    f"FASTEST LAP : "
                    f"{race_fastest_lap['driver']} "
                    f"({race_fastest_lap['time']:.3f}s)"
                )

                print(
                    f"RACE TOP SPEED : "
                    f"{race_top_speed['driver']} "
                    f"({race_top_speed['speed']} km/h)"
                )

                print("=" * 60)

                drivers[idx]["lap_top_speed"] = 0
