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

