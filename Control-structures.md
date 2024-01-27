## If Statement

```php
$condition = true;

if ($condition) {
    // Code to execute if the condition is true
}
```

## If-Else Statement

```php
$condition = true;

if ($condition) {
    // Code to execute if the condition is true
} else {
    // Code to execute if the condition is false
}
```

# If-Elseif-Else Statement

```php
$grade = 75;

if ($grade >= 90) {
    // Code for A grade
} elseif ($grade >= 70) {
    // Code for B grade
} else {
    // Code for other grades
}
```

## Switch Statement

```php
$day = "Monday";

switch ($day) {
    case "Monday":
        // Code for Monday
        break;
    case "Tuesday":
        // Code for Tuesday
        break;
    default:
        // Code for other days
}
```

## For Loop

```php
for ($i = 0; $i < 5; $i++) {
    // Code to repeat for each iteration
}
```

## Foreach Loop

```php
$colors = array("red", "green", "blue");

foreach ($colors as $color) {
    // Code to execute for each element in the array
}

foreach ($colors as $i => $color) {
    // Code to execute for each element in the array
}
```

## While Loop

```php
$counter = 0;

while ($counter < 5) {
    // Code to execute while the condition is true
    $counter++;
}
```

## Do-While Loop

```php
$counter = 0;

do {
    // Code to execute at least once, then check the condition
    $counter++;
} while ($counter < 5);
```
