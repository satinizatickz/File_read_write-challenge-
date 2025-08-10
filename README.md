# File_read_write-challenge-
A python program that reads a file, modifiers content(uppercase conversion and writes to a new file with robust error handling 
# File Read & Write Challenge with Error Handling

def read_and_modify_file():
    try:
        # Ask the user for the filename
        filename = input("Enter the name of the file to read: ").strip()

        # Try opening and reading the file
        with open(filename, "r") as file:
            content = file.read()

        # Modify the content (example: convert to uppercase)
        modified_content = content.upper()

        # Ask for new filename to save modified content
        new_filename = input("Enter the name of the new file to save: ").strip()
        with open(new_filename, "w") as new_file:
            new_file.write(modified_content)

        print(f"✅ Modified file saved as '{new_filename}' successfully.")

    except FileNotFoundError:
        print("❌ Error: The file you entered does not exist.")
    except PermissionError:
        print("❌ Error: You don't have permission to read/write this file.")
    except Exception as e:
        print(f"⚠️ An unexpected error occurred: {e}")

# Run the function
if __name__ == "__main__":
    read_and_modify_file()
