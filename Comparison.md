# Week 4: XML vs JSON comparison
 
Team members: Pumipat, Suttiphat
Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.
 
## 1. Identifiers and status
 
How does each format store a patient's `id` and `status`?
 
- XML: The patient ID and status are stored as attributes in the opening `<patient>` tag.
- JSON: The patient ID and status are stored in the `id` and `status` fields of each patient object.
## 2. Lists
 
How does each format store Amina Noor's list of allergies?
 
- XML: Each allergy has its own `<allergy>` tag inside `<allergies>`.
- JSON: The `allergies` field stores both items in an array: `["penicillin", "latex"]`.
## 3. Size
 
Copy the numbers from the **XML vs JSON size** panel on your live site.
 
- patients.xml: 912 characters
- patients.json: 938 characters
- patients.json minified: 585 characters
 
Why is the indented JSON file larger than the minified version, and which one would a web API usually send?
 
Indented JSON is larger because it has extra spaces and line breaks that make it easier to read. A web API usually sends minified JSON because it uses less data.
## 4. Special characters
 
In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?
 
JSON can write "Sepsis & dehydration" directly because the `&` does not need to be escaped. Inside a JSON string, a double quote is written as `\"`, a backslash as `\\`, and a line break as `\n`.
 
## 5. Each student explains one nested value
 
Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.
 
| Student | Path | Value |
| --- | --- | --- |
|Pumipat|`clinic.patients[0].contact.preferredLanguage`| `"Thai"` |
| Suttiphat | `clinic.patients[1].observations[0].unit` | `"mmHg"` |
 
## 6. Which format would you choose?
 
In one or two sentences: when would your team pick JSON, and when would you still pick XML?
 
We would use JSON to send patient data to our clinic website because JavaScript can read it easily. We would use XML when sharing records with a system that already uses XML.