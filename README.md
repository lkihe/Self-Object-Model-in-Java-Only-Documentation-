# Self-Object-Model-in-Java-Only-Documentation-
Using Java, create a representation of the Self Object Model that is usable and allows for various capabilities within a custom "object".

# What is an "object"

- An **Object** is a collection of **slots**.  
  - A slot is a (name ->reference to another object).  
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

## Object Creation

```java
//create a hash map of specified type and create list of messages
class Object {
    Map<String, Object> slots;       // name -> object
    List<String> parentSlots;         // subset of slots that count as parents, works as slots.parentSlots(name) gets the same slot
    List<String> messages;           // optional sequence of messages
    primitiveType primitiveValue;           // optional e.g. number, string. Leave as NULL by default
    PrimitiveFunction PrimitiveFunction;   // optional e.g. addition, printing. Leave as NULL by default
}

```


## Object Functions
---
### Copy 
given an object, return a copy of it
```java
//Just return the current copied object
Object copy(Object selectedObject){
	Object copyObject = this.Object;
	return copyObject;
}
```

### AssignSlot
given an object, a string, and an object, set the slot in the first object named by the string to refer to the second object.

```java
//Make the assigned name in the selectedObject a slot for the slotContent Obejct
Void assignSlot(Object selectedObject, String slotName, Object slotContent){
	selectedObject.slots(slotName) = slotContent;
}
```

### MakeParent
given an object and a string, designate the slot named by the string (if it exists) as a parent slot.
```java
//Check to see if slot exists, if so add to subset parent. Else say it does not exist
void makeParent(Object selectedObject, String slotName) {
    if (selectedObject.slots.has(slotName)) {
        selectedObject.parentSlots.add(slotName);
    } else {
        System.out.println("Slot '" + slotName + "' does not exist.");
    }
}
```
### AssignParentSlot
given an object, a string, and an object, call assignSlot then makeParent.
```java
//Check to see if slot exists, if so add to subset parent. Else say it does not exist
void AssignParentSlot(Object selectedObject, String slotName, Object slotContent) {
	assignSlot(selectedObject, slotName, slotContent);
	makeParent(electedObject, slotName);
}
```
### Print
given an object, produce a printed representation of the object as a string. Alternatively, you may implement draw, which draws a graphical representation of the object.
```java
//Check to see if slot exists, if so add to subset parent. Else say it does not exist
void Print(Object selectedObject) {
	for each (selectedObject.slots: selectedSlot){
	System.out.println("Name: " + selectedSlot.String + "Object: " + selectedSlot.Object);
	}
	if(selectedObject.primitiveValue != NULL){
		System.out.println("Primitive Value: " + selectedObject.primitiveValue);
	}
	
	if(selectedObject.primitiveFunction != NULL){
		System.out.println("Name: " + selectedObject.primitiveFunction);
	}
}
```
### Evaluate
given an object, evaluate it and return the result. If the object has a list of messages, the object copies itself, sends the messages to the copy, and returns the last result.

```java
evaluate(Object selectedObject) {
	Object copiedObject = copy(selectedObject);
	
	if copiedObject contains a primitive function
		//execute primitive function
  
	if(copiedObject.messages not NULL){
		return last entry in list of copiedObject.messages
	}
}
```

### sendAMessage
given an object and a string, send the message to the object. The object corresponding to the message (I.e., in the slot with the same name as the message) is evaluated and returned. If the object doesn’t directly have a slot with that name, recursively look in the parent slots via a breadth-first search.

```java
Object sendAMessage(Object selectedObject, String message) {
	if (selectedObject.slots(message)!=NULL){
		evaluate(selectedObject.slots(message));
		return (selectedObject.slots(message));
	} else {
		//create q queue
		create queue = new queue(Object queuedObject);
		For every parent slot{
			queue.add(selectedObject.parentslot);
		}
		
		for each item in queue{
			return sendAMessage(queuedObject, message);
		}
		
	}
	return NULL;
}

```

### sendAMessageWithParameters
given an object and a string and a second object (the “parameter”), send the message to the first object, passing the second object as a parameter to the message by setting the “parameter” slot on the object. If the object doesn’t directly have a slot with that name, recursively look in the parent slots via a breadth-first search.

```java
Object sendAMessageWithParameters(Object selectedObject, String message, Object parameter) {
    // set the "parameter" slot before evaluation
    assignSlot(selectedObject, "parameter", parameter);

    if (selectedObject.slots(message) != NULL) {
        evaluate(selectedObject.slots(message));
        return (selectedObject.slots(message));
    } else {
        // create queue for BFS
        create queue = new queue(Object queuedObject);
        For every parent slot {
            queue.add(selectedObject.parentslot);
        }

        for each item in queue {
            return sendAMessageWithParameters(queuedObject, message, parameter);
        }
    }
    return NULL;
}

```
---
---
