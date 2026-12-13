# Author: Vanita Chulie
# IT 140 - Project Two: Haunted Victorian Manor Text Adventure Game


def show_instructions():
    """Print the game backstory, goal, and valid player commands."""
    print("Haunted Victorian Manor")
    print(
        "Lord Malakor has awakened an ancient shadow curse trapping you "
        "inside the estate."
    )
    print(
        "Gather all 7 sacred relics, then enter the Crypt to banish him "
        "before midnight!"
    )
    print("Move commands: go north, go south, go east, go west")
    print("Add to Inventory: get 'item name'")
    print("-" * 65)


def show_status(current_room, inventory, rooms):
    """Display the player's current room, inventory, and any visible relic."""
    print(f"\nYou are in the {current_room}")
    print(f"Inventory: {inventory}")

    # Display the relic in the room if one exists and is not yet collected
    room_item = rooms[current_room].get("item")
    if room_item and room_item != "Lord Malakor" and room_item not in inventory:
        print(f"You see a {room_item}")

    print("-" * 22)


def main():
    """Run the main gameplay loop for Haunted Victorian Manor."""
    # Dictionary matching the 3x3 Haunted Victorian Manor map and villain
    rooms = {
        "Foyer": {
            "north": "Grand Hall",
            "west": "Kitchen",
            "east": "Dining Room",
        },
        "Kitchen": {
            "east": "Foyer",
            "north": "Library",
            "item": "Bundle of Sage",
        },
        "Dining Room": {
            "west": "Foyer",
            "north": "Conservatory",
            "item": "Blessed Chalice",
        },
        "Grand Hall": {
            "south": "Foyer",
            "north": "Study",
            "west": "Library",
            "east": "Conservatory",
            "item": "Silver Lantern",
        },
        "Library": {
            "south": "Kitchen",
            "north": "Observatory",
            "east": "Grand Hall",
            "item": "Ancient Grimoire",
        },
        "Conservatory": {
            "south": "Dining Room",
            "west": "Grand Hall",
            "item": "Moonstone Amulet",
        },
        "Study": {
            "south": "Grand Hall",
            "west": "Observatory",
            "east": "Crypt",
            "item": "Skeleton Key",
        },
        "Observatory": {
            "south": "Library",
            "east": "Study",
            "item": "Starlight Mirror",
        },
        "Crypt": {
            "west": "Study",
            "villain": "Lord Malakor",
        },
    }

    total_relics = 7
    current_room = "Foyer"
    inventory = []

    show_instructions()

    while True:
        # Check win/loss condition upon entering the room containing the villain
        if "villain" in rooms[current_room]:
            villain = rooms[current_room]["villain"]
            print(f"\nYou step into the {current_room} and confront {villain}!")
            if len(inventory) == total_relics:
                print(
                    f"Congratulations! You gathered all {total_relics} sacred "
                    f"relics, banished {villain}, and broke the shadow curse!"
                )
            else:
                print(
                    f"The shadow curse overwhelms you before you gathered all "
                    f"{total_relics} relics... GAME OVER!"
                )
            print("Thanks for playing the game. Hope you enjoyed it.")
            break

        show_status(current_room, inventory, rooms)
        player_input = input("Enter your move: ").strip()

        if not player_input:
            print("Invalid command. Please enter a move or get command.")
            continue

        parts = player_input.split(maxsplit=1)
        action = parts[0].lower()

        # Handle movement commands
        if action == "go" and len(parts) == 2:
            direction = parts[1].lower()
            if direction in ("north", "south", "east", "west"):
                if direction in rooms[current_room]:
                    current_room = rooms[current_room][direction]
                else:
                    print("You can't go that way!")
            else:
                print("Invalid direction. Use north, south, east, or west.")

        # Handle item collection commands
        elif action == "get" and len(parts) == 2:
            requested_item = parts[1].strip().strip("'\"")
            room_item = rooms[current_room].get("item")

            if room_item and requested_item.lower() == room_item.lower():
                if room_item not in inventory:
                    inventory.append(room_item)
                    print(f"{room_item} retrieved!")
                    if len(inventory) == total_relics:
                        print(
                            f"You have all {total_relics} sacred relics! Head "
                            "to the Crypt to banish Lord Malakor."
                        )
                else:
                    print(f"You already collected the {room_item}.")
            else:
                print(f"Can't get {requested_item}!")

        # Handle invalid commands
        else:
            print(
                "Invalid command. Use 'go <direction>' or 'get <item name>'."
            )


if __name__ == "__main__":
    main()
