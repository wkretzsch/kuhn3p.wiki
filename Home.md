Hi!

I worked myself through parts of the `kuhn3p` package and thought I'd share what I've found.

# How the game works

This package implements a three person version of Kuhn poker.  There are four cards in the deck: Jack, Queen, King, and Ace. Ace is high.  At the beginning of a hand, the deck is shuffled and one card is discarded face down.  The other three cards are dealt to the three players.  Players may either raise, call, fold or check, depending on the state of the game.  The first player may either raise or check. All subsequent players may only raise if the previous player checked. That is, a re-raise is not allowed.  Once a player has raised, all other players can either call or fold.  When all players have either called or folded there is a showdown.  If all players checked, or less than two players folded, then all players who called or raised reveal their hand.  The player with the highest card wins the pot.  There is no [mucking](https://en.wikipedia.org/wiki/Showdown_%28poker%29) of cards if there is a showdown.  There are exactly 13 possible betting sequences (see `betting.py`).

# Understanding how a player works

All player scripts inherit from `kuhn3p/Player.py`.  `Player.py` defines the `Player` class.  This class defines four functions: `__init__`, `start_hand`, `act`, and `end_hand`.  Of the four, only `act` returns a value and needs to be overridden by the user.

## __init__()

This is the player constructor. It is called only once at the very beginning of the simulation run.  This is where one-time setup may occur.  No parameters will be passed to the constructor during the simulation.

## start_hand(position, card)

This method is called once at the beginning of a hand.  It has two parameters: `position` and `card`.  `position` is an integer between 0 and 2 that defines where in the bidding order the player lies.  `card` is an integer between 0 and 3 that represents the card that has been dealt to the player (0=Jack, 3=Ace).  Users may override this function to perform calculations that would be appropriate to be called at this point in the game.

## act(state, card)

This method is called during the bidding round. A return value of 0 or 1 is expected by the caller. This method may be called multiple times during a bidding round.  Two parameters (`state` and `card`) are passed in.  `card` is the same as was passed in during `start_hand`.  `state` is an integer that represents the current state of bidding.  I am still trying to figure out exactly what each possible value means.  Returning 0 means calling or checking, and returning 1 means raising or folding, depending on the betting state.

## end_hand(position, card, state, shown_cards)

This method is called after the showdown. All information about the hand is passed to the player one last time before the next hand is dealt.

# States explained

The `state` variable holds the current betting state of the game as an integer that is greater than -1 and less than 25.  Values in the range [0, 11] indicate an internal state, and values in the range [12, 24] indicate a terminal betting sequence. 

## Internal states

I'll be coding betting choices that have been made in the past in the following way:

    H = Check
    C = Call
    R = Raise
    F = Fold
    N = No choices so far

State | Player | Betting sequence so far
----- | ------ | -----------------------
0 | 0 | N
1 | 1 | H
2 | 2 | HH
3 | 0 | HHR
4 | 1 | R
5 | 2 | HR
6 | 0 | HRF
7 | 1 | HHRF
8 | 2 | RF
9 | 0 | HRC
10| 1 | HHRC
11| 2 | RC 

## Terminal States

State | Player who raised | Complete betting sequence
------|-------------------|--------------------------
12 | NA | HHH
13 | 0 | RFF
14 | 1 | HRFF
15 | 2 | HHRFF
16 | 0 | RCF
17 | 1 | HRCF
18 | 2 | HHRCF
19 | 0 | RFC
20 | 1 | HRFC
21 | 2 | HHRFC
22 | 0 | RCC
23 | 1 | HRCC
24 | 2 | HHRCC

The player who raised can be found with the function `betting.bettor(state)`, but only from terminal sequence states.
