# Self-Object-Model-in-Java-Only-Documentation-
Using Java, create a representation of the Self Object Model that is usable and allows for various capabilities within a custom "object".

# What is an "object"

- An **Object** is a collection of **slots**.  
  - A slot is a (name → reference to another object).  
  - Some slots can be marked as **parents**, which enable inheritance / extra behavior when used with certain functions.

- When an Object is **evaluated**:  
  - By default, evaluation produces a **copy of the object**.  
  - (*Important*: it’s not just the same reference.)

---

### Types of Objects

1. **Regular Objects**
   - Just slots pointing to other objects.  
   - May also have a **list of messages** (like instructions).  
   - If a slot called 'parameter' exists, the object acts like a **function definition**:  
     - On evaluation → a copy is made.  
     - The messages are then sent to the copy.  

2. **Primitive Data Objects**
   - Holds a **primitive value** (e.g., number, string, any "regular" variable).  
   - Can still have **slots** attached.  
   - On evaluation → produce a copy with the **same primitive value**.

3. **Primitive Function Objects**
   - Contains a **built-in function** (e.g., arithmetic).  
   - On evaluation → a copy is made.  
   - Instead of processing messages, the primitive function within is executed with the copy as input.
   - These objects **do not** hace any slots.

---
---
# Object Creation and Functions

---
