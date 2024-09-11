import json
import os

def convert_recipe(recipe_data):
    """Converts a Fabric Create recipe to a Forge-compatible one."""

    # Remove Fabric-specific conditions
    if "fabric:load_conditions" in recipe_data:
        del recipe_data["fabric:load_conditions"]

    # Adjust fluid amounts
    for result in recipe_data.get("results", []):
        if "fluid" in result:
            result["amount"] = int(result["amount"] / 81)

    # Update tag prefixes
    for ingredient in recipe_data.get("ingredients", []):
        if "tag" in ingredient and ingredient["tag"].startswith("c:"):
            ingredient["tag"] = "forge:" + ingredient["tag"][2:]

    return recipe_data

def process_recipes(input_dir, output_dir):
    """Processes all JSON recipe files in the input directory and saves the converted versions to the output directory."""

    if not os.path.exists(output_dir):
        os.makedirs(output_dir)

    for filename in os.listdir(input_dir):
        if filename.endswith(".json"):
            input_path = os.path.join(input_dir, filename)
            output_path = os.path.join(output_dir, filename)

            try:
                with open(input_path, 'r') as f:
                    recipe_data = json.load(f)

                modified_data = convert_recipe(recipe_data)

                with open(output_path, 'w') as f:
                    json.dump(modified_data, f, indent=4)

                print(f"Converted {filename} successfully!")

            except (json.JSONDecodeError, OSError) as e:
                print(f"Error processing {filename}: {e}")

# Get input and output directories from the user
input_dir = input("Enter the path to the Fabric 'compacting' directory: ")
output_dir = input("Enter the desired output directory for Forge recipes: ")

process_recipes(input_dir, output_dir)
