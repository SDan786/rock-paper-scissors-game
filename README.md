# rock-paper-scissors-game

import random 

p_score=0
c_score=0
# rock paper scissors game

def get_choices():
        player_choices = input('enter your choices rock , paper , scissors  ').lower()
        computer_choices = ['rock', 'paper', 'scissors']
        computer = random.choice(computer_choices)  
        return player_choices, computer

while True :
  play = input ('do you want to play rock , paper , scissors write yes or no').lower()

       
  if play != 'no' :
    player_choices, computer = get_choices()
    if (player_choices == 'rock') or \
    (player_choices == 'paper') or \
    (player_choices == 'scissors')   :
        print(f"Player chose {player_choices} and computer chose {computer}")
        if player_choices == computer:
           print("It's a tie!")
        elif (player_choices == 'rock' and computer == 'scissors') or \
           (player_choices == 'paper' and computer == 'rock') or \
           (player_choices == 'scissors' and computer == 'paper'):
           print("Player wins 🎉")
           p_score += 1
        else:
           print("Computer wins 🤖")
           c_score += 1
     else:
        print('Invalid input')

  else :
    print ('Game Over , thanks for playing ')
    print (f'Final score is player {p_score} and computer {c_score}')
    break
