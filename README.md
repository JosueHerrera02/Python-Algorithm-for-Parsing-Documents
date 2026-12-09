# Project Description
### Portfolio Project by Josue Samuel Herrera Vargas 

## Scenario

This project automates the process of removing specific IP addresses from an allow list. The script reads the contents of an allow list file, removes any IP addresses that appear in a predefined remove list, and updates the original file with the revised list.

---

## Step 1: Open the File That Contains the Allow List

First, assign the file name to the variable `import_file`. Then, create a list called `remove_list` that contains the IP addresses that should be removed from the allow list.

```python
import_file = "allow_list.txt"

remove_list = [
    "192.168.97.225",
    "192.168.158.170",
    "192.168.201.40",
    "192.168.58.57"
]
```

---

## Step 2: Read the File Contents

Open the file in read mode and store its contents in the variable `ip_addresses`.

```python
with open(import_file, "r") as file:
    ip_addresses = file.read()
```

This reads all the IP addresses from the file as a single string.

---

## Step 3: Convert the String into a List

Convert the contents of the file from a string into a list using the `.split()` method.

```python
ip_addresses = ip_addresses.split()
```

This allows each IP address to be accessed individually for comparison and modification.

---

## Step 4: Iterate Through the Remove List

Create a `for` loop that iterates through each IP address in the `ip_addresses` list.

```python
for element in ip_addresses:
```

This loop checks every IP address currently stored in the allow list.

---

## Step 5: Remove IP Addresses That Are on the Remove List

Build a conditional statement that checks whether the current IP address exists in the remove list. If it does, remove it from the allow list.

```python
for element in ip_addresses:

    # Build conditional statement
    # If current element is in `remove_list`,
    if element in remove_list:

        # Then current element should be removed from `ip_addresses`
        ip_addresses.remove(element)
```

After removing the unwanted IP addresses, convert the list back into a string.

```python
ip_addresses = " ".join(ip_addresses)
```

---

## Step 6: Update the File with the Revised List of IP Addresses

Use a `with` statement to open the file in write mode and overwrite its contents with the updated IP address list.

```python
with open(import_file, "w") as file:

    # Rewrite the file, replacing its contents with `ip_addresses`
    file.write(ip_addresses)
```

To verify the changes, reopen the file, read its contents, and print the updated allow list.

```python
# Use `with` to open and read the file once again to see the updates

with open(import_file, "r") as file:
    text = file.read()

# Print the text to display the contents

print(text)
```

---

### Full Algorithm Code <a href="//imgur.com/a/arMXv4q">here</a>

## Summary

This Python script demonstrates how to manage an IP allow list by reading data from a file, converting the data into a list, removing unauthorized IP addresses, converting the updated list back into a string, and rewriting the file with the revised information. This automation helps maintain accurate access control records while reducing the risk of manual errors. This project relates to cybersecurity as it automates the management of an IP allow list, which is a security control used to restrict access to trusted users, devices, or networks. The script reads a file containing authorized IP addresses, compares them against a list of IP addresses that should no longer have access, removes any matching entries, and updates the allow list with the revised information. By automating this process, the script helps maintain accurate access controls, reduces the risk of unauthorized access, minimizes human error, and supports network security best practices by ensuring that only approved IP addresses remain authorized to access protected resources.
