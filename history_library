from datetime import datetime

history = []


def add_history(value):
    current_time = datetime.now()
    data = {
        "value": value,
        "order": current_time.strftime("%d-%m-%Y %I:%M:%S %p"),
    }
    history.append(data)


def show_history():
    for data in history:
        print(f"Action: {data['value']}")
        print(f"Date & Time: {data['order']}")


def clear_history():
    if not history:
        print("No history added")
        return
    history.clear()


def delete_history(index):
    if 0 <= index < len(history):
        history.pop(index)
    else:
        print("Invalid Index")


def export(filename="history.txt"):
    with open(filename, "w") as file:
        for data in history:
            file.write(f"Value:{data['value']}\n")
            file.write(f"Date & time:{data['order']}\n")


def count():
    return len(history)


def search(word):
    result = False
    target = str(word).lower()
    for data in history:
        if target in str(data["value"]).lower():
            print(f"Action: {data['value']}")
            print(f"Date & time: {data['order']}")
            result = True
    if not result:
        print("No search result found")


def update(index, nvalue):
    if 0 <= index < len(history):
        history[index]["value"] = nvalue
        history[index]["order"] = datetime.now().strftime("%d-%m-%Y %I:%M:%S %p")
        print("History updated")
    else:
        print("Invalid Index")
        
