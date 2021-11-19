# Welcome to GoEngGirl2021SWE!

```
import requests

api = "https://deckofcardsapi.com/api/deck/"

new_deck = "new/shuffle/?deck_count=1"
shuffle = '/shuffle/?remaining=true'
draw_card = '/draw/?count='
return_cards = '/return/'
count = '5'
hand = []
rounds = 0;

deck_of_cards = requests.get(api + new_deck)
deck_info = deck_of_cards.json()
deck_id = deck_info['deck_id']

draw = requests.get(api + deck_id + draw_card + count).json()

for card in draw['cards']:
    value = card['___________________']
    hand.append(value)
    
print(hand)

    
while(len(hand) > 0):
    
    guess = input('Do you have a ______? (ACE, JACK, QUEEN, KING): ')
    print(guess)
    if guess in hand:
        hand.remove(guess)
        print('You found a match for ' + guess)
        
        
    else:
        
        gofish = input('Go Fish? (1 = Yes, 0 = No): ')
        
        if(gofish == '0'):
            continue;
        
        draw = requests.get(api + deck_id + draw_card + '1').json()

        fish = draw['cards'][0]
        value = fish['____________']

        if value in hand:
            hand.remove(value)
            print('You found a match for ' + value)
    rounds += 1

print('It took {0} rounds to win the game!'.format(rounds))

```
