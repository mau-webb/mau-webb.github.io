---
id: da354b-ht26
title: "Modul 4 - Listor & Lexikon"
---

# Modul 4 - Listor & Lexikon

## Föreläsning

<div class="frame">
    <embed src="../pdf/2026-lists.pdf" type="application/pdf" width="100%" height="485px">
</div>

## Dagens exempel

### Strängar som sekvens av data

```python
# Låter användaren ange en sträng
text = input("Ange en text: ")

# Kontrollerar av strängen *bara* innehåller siffror
if text.isdigit():
    print("Innehåller bara siffror")
else:
    print("Innehåller inte bara siffror")

# Kontrollerar av strängen *bara* innehåller siffror
if text.isalpha():
    print("Innehåller bara bokstäver")
else:
    print("innehåller inte bara bokstäver")

# Skriver ut strängen i stora bokstäver (versaler)
print(text.upper())

# Skriver ut strängen i små bokstäver (gemener)
print(text.lower())

def get_first_and_last_character(text):
    '''
    Funktionen skriver ut den första & sista bokstaven i en sträng

    Args:
        text (str) : Texten som vi använder i funktionen
    '''
    print(f"Texten: {text} börjar på {text[0]} och slutar på {text[-1]}")

# Frågar användaren efter hens namn
user_text = input("Ange en text: ")

# Kör funktionen "get_first_and_last_character" och med användarens namn
get_first_and_last_character(user_text)
```

### Listor

```python
# En lista med siffror
numbers = [5, 10, 20, 17, 18, 200]

# Frågar användaren efter ett nummer, och gör om det till ett tal
user_number = int(input("Ange nummer: "))

# Lägger in talet först i listan
numbers.insert(0, user_number)

# Tar bort värdet 17 från listan
numbers.remove(17)

# Skriver ut alla tal i listan
for nr in numbers:
    print(nr, end=" ")
```

### En boklista

```python
def print_books(book_list):
    """
    Skriver ut en lista bestående av boktitlar

    Args:
        book_list (list) : En lista med boktitlar
    """
    print("Böcker")
    print("======")
    for book in book_list:
        print(f"- {book}")
    print()

# Skapar en lista med två boktitlar
books = ["Sagan om ringen", "Harry Potter"]

# Skriver ut listan på boktitlar
print_books(books)

# Lägger till en boktitel i listan
books.append("Liftarens guide till galaxen")

# Skriver ut listan på boktitlar
print_books(books)

# Frågar användaren efter en boktitel
new_book = input("Ange en bok: ")
# Lägger till boktiteln på plats 1 i listan
books.insert(1, new_book)

# Skriver ut listan på boktitlar
print_books(books)

# Frågar användaren om en boktitel att ta bort från listan
delete_book_title = input("Ange titel du vill ta bort: ")


if delete_book_title in books:
    # Om botiteln finns i listan - ta bort den
    recent_delete_book = delete_book_title
    books.remove(delete_book_title)
    print(f"Boken {recent_delete_book} har tagits bort!")
else:
    # Om boktiteln inte finns i listan - meddela detta till användaren
    print("Boken finns inte i listan")

# Skriver ut listan på boktitlar
print_books(books)

# Ta bort och returnera sista boken i listan
deleted_book = books.pop()
# Skriv ut vilken bok som togs bort (den som var sist i listan)
print(f"Boken {deleted_book} har tagit bort!")

# Skriver ut listan på boktitlar
print_books(books)
```

### Listor & Lexikon

```python
"""
Ett husdjur har följande:
- Namn
- Djur
- Ålder
- Färger
"""

def print_pet(pet):
    """Skriver ut ett hurdjur

    Args:
        pet (dict) : Ett lexikon som representerar ett husdjur
    """
    print(pet["name"])
    print("*"*10)
    print(f"Djur: {pet['animal']}")
    print(f"Ålder: {pet['age']}")
    print(f"Färger: {", ".join(pet["colors"])}")
    print()

pets = [{
    "name": "Malte",
    "animal": "Hund",
    "age": 5,
    "colors": ["Vit"]
}, {
    "name": "August",
    "animal": "Sköldpadda",
    "age": 18,
    "colors": ["Grön", "Brun"]
}]

pets.append({
    "name": "Taipei",
    "animal": "Katt",
    "age": 7,
    "colors": ["Gul", "Brun"]
})


for pet in pets:
    print_pet(pet)
```
