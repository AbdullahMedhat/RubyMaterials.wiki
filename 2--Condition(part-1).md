## Overview
We mention condition when we have one or more situations, for example, you can say when if I wake up before 8 AM, I will drink coffee at home and if not I will drink the coffee at the office, so we have 2 scenarios here, let's try structure these in a good format

```
if "I wake up before 8AM" -> condition
  "I will drink coffee at home" -> action
else "if not" -> another condition
  "I will drink coffee at the office" -> another action
end
```

See, we needed to do an action depends on a condition for multiple scenarios
Conditions in ruby have a code structure
- `if condtion`
- `  do action` this action will apply if the coniditon is true
- `else`
- `	do action` this action will apply if the condition is false
- `end`
 
---

## Example
let's make a small game, the user will have to guess an actor name from given names, and the user wins if he selected 'Will Smith'
```
puts "please guess name from these names [Tom Hanks, Will Smith, Brad Pitt]"
user_guess = gets.chomp

if user_guess == 'Will Smith'
  puts 'You are lucky, your guess is true!'
else
  puts 'You are unlucky, try again!'
end
```

## Explanation
- `puts "please guess name from these names [Tom Hanks, Will Smith, Brad Pitt]"` we display a message to the user to understand that he/she should guess name from the given names 
- `user_guess = gets.chomp` we declare a new variable called 'user_guess' to hold the user input(the actor name)
- `if user_guess == 'Will Smith'` if the user input equal to 'Will Smith' we display a message for winning `puts 'You are lucky, your guess is true!'`
  
- `else` Overwise if the user entered a wrong name we display a message for losing `puts 'You are unlucky, try again!'`
- `end` we close the 'if condition' block code.