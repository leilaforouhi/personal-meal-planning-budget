import json
from pathlib import Path
from datetime import date, timedelta

DATA_FILE = Path("meal_planner.json")

DAYS = [
    "Monday",
    "Tuesday",
    "Wednesday",
    "Thursday",
    "Friday",
    "Saturday",
    "Sunday"
]

MEAL_TYPES = ["Breakfast", "Lunch", "Dinner"]


def load_data():
    if not DATA_FILE.exists():
        return {"recipes": [], "schedule": []}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))

        if not isinstance(data, dict):
            return {"recipes": [], "schedule": []}

        data.setdefault("recipes", [])
        data.setdefault("schedule", [])

        if not isinstance(data["recipes"], list):
            data["recipes"] = []

        if not isinstance(data["schedule"], list):
            data["schedule"] = []

        return data

    except (OSError, json.JSONDecodeError):
        print("Warning: Could not load meal planner data.")
        return {"recipes": [], "schedule": []}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


def next_id(records):
    return max(
        (item.get("id", 0) for item in records),
        default=0
    ) + 1


def add_recipe(data):
    name = input("Recipe name: ").strip()
    if not name:
        print("Recipe name cannot be empty.")
        return

    category = input("Recipe category: ").strip()
    if not category:
        print("Category cannot be empty.")
        return

    try:
        cost = float(input("Estimated cost: "))
        if cost < 0:
            raise ValueError

        servings = int(input("Number of servings: "))
        if servings <= 0:
            raise ValueError

    except ValueError:
        print("Enter a valid cost and positive serving count.")
        return

    recipe = {
        "id": next_id(data["recipes"]),
        "name": name,
        "category": category,
        "cost": cost,
        "servings": servings,
        "ingredients": input("Main ingredients: ").strip()
    }

    data["recipes"].append(recipe)
    save_data(data)
    print("Recipe added successfully.")


def list_recipes(data):
    recipes = data["recipes"]

    if not recipes:
        print("No recipes found.")
        return

    print("\n=== Recipe Collection ===")

    for recipe in recipes:
        print(
            f"\nID: {recipe.get('id')}"
            f"\nName: {recipe.get('name')}"
            f"\nCategory: {recipe.get('category')}"
            f"\nCost: {recipe.get('cost', 0):.2f}"
            f"\nServings: {recipe.get('servings')}"
            f"\nIngredients: {recipe.get('ingredients', '')}"
        )


def schedule_meal(data):
    if not data["recipes"]:
        print("Add a recipe before scheduling a meal.")
        return

    list_recipes(data)

    try:
        recipe_id = int(input("Recipe ID: "))
    except ValueError:
        print("Enter a valid recipe ID.")
        return

    recipe = next(
        (
            item for item in data["recipes"]
            if item.get("id") == recipe_id
        ),
        None
    )

    if recipe is None:
        print("Recipe not found.")
        return

    print("\nDays:")
    for index, day in enumerate(DAYS, start=1):
        print(f"{index}. {day}")

    try:
        day_choice = int(input("Select day: "))
        if not 1 <= day_choice <= 7:
            raise ValueError
    except ValueError:
        print("Invalid day selection.")
        return

    print("\nMeal types:")
    for index, meal in enumerate(MEAL_TYPES, start=1):
        print(f"{index}. {meal}")

    try:
        meal_choice = int(input("Select meal type: "))
        if not 1 <= meal_choice <= len(MEAL_TYPES):
            raise ValueError
    except ValueError:
        print("Invalid meal selection.")
        return

    day = DAYS[day_choice - 1]
    meal_type = MEAL_TYPES[meal_choice - 1]

    existing = next(
        (
            item for item in data["schedule"]
            if item.get("day") == day
            and item.get("meal_type") == meal_type
        ),
        None
    )

    if existing:
        confirm = input(
            "A meal is already scheduled here. Replace it? (yes/no): "
        ).strip().lower()

        if confirm != "yes":
            print("Scheduling cancelled.")
            return

        existing["recipe_id"] = recipe_id
        existing["recipe_name"] = recipe["name"]
    else:
        data["schedule"].append({
            "id": next_id(data["schedule"]),
            "day": day,
            "meal_type": meal_type,
            "recipe_id": recipe_id,
            "recipe_name": recipe["name"]
        })

    save_data(data)
    print("Meal scheduled successfully.")


def show_weekly_plan(data):
    if not data["schedule"]:
        print("No meals scheduled.")
        return

    print("\n=== Weekly Meal Plan ===")

    for day in DAYS:
        print(f"\n{day}")

        daily_meals = [
            item for item in data["schedule"]
            if item.get("day") == day
        ]

        if not daily_meals:
            print("  No meals planned.")
            continue

        for meal_type in MEAL_TYPES:
            for item in daily_meals:
                if item.get("meal_type") == meal_type:
                    print(
                        f"  {meal_type}: {item.get('recipe_name')}"
                    )


def remove_meal(data):
    if not data["schedule"]:
        print("No scheduled meals to remove.")
        return

    show_weekly_plan(data)

    try:
        schedule_id = int(input("Schedule record ID to remove: "))
    except ValueError:
        print("Enter a valid ID.")
        return

    item = next(
        (
            entry for entry in data["schedule"]
            if entry.get("id") == schedule_id
        ),
        None
    )

    if item is None:
        print("Schedule record not found.")
        return

    data["schedule"].remove(item)
    save_data(data)
    print("Scheduled meal removed.")


def calculate_budget(data):
    if not data["schedule"]:
        print("No scheduled meals available.")
        return

    recipe_lookup = {
        recipe.get("id"): recipe
        for recipe in data["recipes"]
    }

    total = 0.0
    print("\n=== Weekly Meal Budget ===")

    for item in data["schedule"]:
        recipe = recipe_lookup.get(item.get("recipe_id"))

        if recipe is None:
            continue

        cost = recipe.get("cost", 0)

        if not isinstance(cost, (int, float)):
            continue

        total += cost

        print(
            f"{item.get('day')} - {item.get('meal_type')}: "
            f"{item.get('recipe_name')} ({cost:.2f})"
        )

    print(f"\nEstimated weekly cost: {total:.2f}")


def main():
    data = load_data()

    while True:
        print("\n=== Personal Meal Planning Budget ===")
        print("1. Add recipe")
        print("2. View recipes")
        print("3. Schedule a meal")
        print("4. View weekly meal plan")
        print("5. Remove scheduled meal")
        print("6. Calculate weekly budget")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_recipe(data)
        elif choice == "2":
            list_recipes(data)
        elif choice == "3":
            schedule_meal(data)
        elif choice == "4":
            show_weekly_plan(data)
        elif choice == "5":
            remove_meal(data)
        elif choice == "6":
            calculate_budget(data)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
