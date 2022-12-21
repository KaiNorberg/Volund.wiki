## IsHeld

To check if the A key is currently being held the following can be written:

```java
if Input:IsHeld('A') then
    -- Do Something
end
```

## IsPressed

To check if the A key has been pressed the following can be written, keep in mind that this will only return true once for each time the key is pressed down:

```java
if Input:IsPressed('A') then
    -- Do Something
end
```

## IsMouseButtonHeld

To check if a mouse button is currently being held down the following can be written, keep in mind that the numbers 0, 1 and 2 are being used to represent the left, right and middle mouse buttons respectively:

```java
if Input:IsMouseButtonHeld(0) then
    -- Do Something
end
```

## IsMouseButtonPressed

To check if a mouse button has been pressed the following can be written, keep in mind that the numbers 0, 1 and 2 are being used to represent the left, right and middle mouse buttons respectively:

```java
if Input:IsMouseButtonPressed(0) then
    -- Do Something
end
```

## GetScrollPosition

To retrieve the current position of the scroll wheel and store it in a variable X the following can be written:

```java
X = Input:GetScrollPosition()
```

## GetMousePosition

To retrieve the current position of the mouse and store it in a variable X the following can be written:

```java
X = Input:GetMousePosition()
```
