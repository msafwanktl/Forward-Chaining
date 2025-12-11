rules = [
    {"if": {"runny nose", "sneezing"}, "then": "Cold"},
    {"if": {"fever", "cough"},         "then": "Flu"},
    {"if": {"Flu"},                    "then": "Needs Rest"}
]

def forward_chaining(symptoms):
    facts = set(symptoms)
    diagnosed = []

    changed = True
    while changed:
        changed = False
        for rule in rules:
            if rule["if"].issubset(facts):
                disease = rule["then"]
                if disease not in diagnosed:
                    diagnosed.append(disease)
                    facts.add(disease)      
                    changed = True

    return diagnosed

my_symptoms = ["fever", "cough"]
print(f"Symptoms: {my_symptoms}")

result = forward_chaining(my_symptoms)
print("Conclusion:", result)

print("-" * 30)

my_symptoms_2 = ["runny nose", "sneezing"]
print(f"Symptoms: {my_symptoms_2}")

result_2 = forward_chaining(my_symptoms_2)
print("Conclusion:", result_2)
