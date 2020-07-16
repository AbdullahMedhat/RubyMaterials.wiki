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

---

## Example
let's make a small game, the user will have to guess an actor name from given names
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
- `puts "please guess name from these names [Tom Hanks, Will Smith, Brad Pitt]"` we display a message to the user
-
-
-
