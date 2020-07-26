# Let's deep more in 'Conditions'
## Problem
So What if we have more than one scenario? for example, let's do a small game that the user can select a color from given colors and we the program will display information about his/her personality


## Solution
```
puts 'Please select a color from these colors [orange, gold, green, blue]'
user_color = gets.chomp

if user_color == 'orange'
  puts ' you tend to be action-oriented and are comfortable taking risks. You probably also tend to be competitive and seek out adventures with opportunities to push the boundaries. Living in the moment and enjoying an adaptable time schedule are important to you.'
elsif user_color == 'gold'
  puts 'you tend to need structure and organization. If you’re a Gold, then order, rules, respect, and dependability are important to you. Time is a key part of your life if you’re a Gold personality type. You need to be on time and want others to be punctual as well. Following the plan or schedule it best for you.'
elsif user_color == 'green'
  puts 'you can find innovative thinking and problem solving exciting. If you’re a Green, you tend to be able to see the big picture and able to effectively analyze situations. Thinking outside the box is a real strength. You also have an extreme need to be right.'
elsif user_color == 'blue'
  puts 'you value relationships and harmony. Genuine kindness, sincerity, and compassion are important to you. You enjoy opportunities to work with others and collaborate and any opportunity to develop a connection.'
else
  puts 'Try again with entering right the color name'
end
```


## Explanation
- `puts 'Please select a color from these colors [orange, gold, green, blue]'` we display a message to the user to pick a color from the given colors.
- `user_color = gets.chomp` we declare a new variable called 'user_color' to hold the user input(the color)
- First condition `if user_color == 'orange'` we check if the user_color is equal to `'oranage'` so the condition is true then the user selected the 'orange' color and we will display information how 'oranage' reflect in the user personality. `puts ' you tend to......'`, if the condition is false, so we will move the next condition.

- Second condition `elsif user_color == 'gold'` we check if the user_color is equal to `'gold'`
'NOTE: This condition will run in case the first condition was false'
if the condition is true so will display information on how 'gold' reflects in the user personality, if the condition is false, so we will move the next condition.

- Third `elsif user_color == 'green'` and Fourth `elsif user_color == 'blue'` conditions,  are the same as the second condition.

- Last condition `else`,\ and this means if all previous conditions false, do the 'else' action, in other words, that means the user didn't enter a color of the given colors, or maybe entered any string, in this case, we need to notify the user there's something going wrong, in this case, we display a message `puts 'Try again with entering right the color name'`