from CRUD_Python_Module import CRUD

username = "aacuser"
password = "SNHU1234"

crud = CRUD(username, password)

test_data = {
      "name": "SNHU Test Animal",

    "animal_type": "Dog",

    "breed": "Golden Retriever",

    "age_upon_outcome": "2 years",

    "outcome_type": "Adoption"
}

insert_result = crud.create(test_data)

print("Insert result:", insert_result)

query = {"name": "SNHU Test Animal"}

results = crud.read(query)

for doc in results:
    print(doc)
