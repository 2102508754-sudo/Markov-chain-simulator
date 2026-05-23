# Hackathon Markov Chain Simulator

Ever wonder why you can spend five hours coding, hit one tiny bug, and suddenly find yourself staring at the ceiling for an hour? 

This lightweight, interactive web simulator models the beautiful chaos of a 24-hour hackathon workflow using the math of a Markov Chain. It lets you tweak the exact odds of your behavior and watch the transitions play out in real-time.

## The Math Behind the Madness: What is a Markov Chain?

A Markov Chain is a statistical way to model a system that constantly jumps from one state to another. The catch? The system has absolute amnesia. 

Here are the three pieces that make it work:

1. **State Space:** All the possible situations you can find yourself in. In our hackathon universe, there are only three: Coding, Debugging, and Resting.
2. **Memorylessness (The Markov Property):** The golden rule. The odds of what you do next depend *only* on what you are doing right now. If you are currently debugging, the math doesn't care that you just wrote flawless code for six hours straight. Your past is entirely erased.
3. **Transition Matrix:** A grid that lays out the exact odds of your next move. Every row represents your current state, and the columns are where you might go next. Since you always have to go *somewhere* (even if it's just staying in the same state), each row must add up to exactly 100%.

## How the Simulation Works (Under the Hood)

This tool is built with pure, vanilla HTML, CSS, and JavaScript. No external libraries, no heavy frameworks. 

When you smash that "Step Forward" button, the engine does a few things in the background:
1. **Checks the Odds:** It grabs the live probabilities from the table based on exactly what you are doing right now.
2. **Keeps You Honest:** It verifies that your current row adds up to exactly 1.0 (no breaking the laws of probability here).
3. **Rolls the Dice:** It generates a random decimal between 0.0 and 1.0.
4. **Calculates the Jump:** It checks that random roll against your matrix. Let's say you are Coding, with a 70% chance to keep Coding and a 20% chance to start Debugging. If the dice rolls 0.45, you stay in the zone. If it rolls 0.85, welcome to bug city.
5. **Updates the Screen:** The UI highlights your new state and logs exactly how the math played out in the terminal box.

## How to Run

No build steps, no dependency hell. 
1. Clone the repository.
2. Open `index.html` in your favorite web browser.
3. Mess with the transition odds in the matrix.
4. Click "Step Forward" and watch the chain react.

## The Bigger Picture: From Hackathons to AI Agents

Sure, this is a fun way to model sleep deprivation, but Markov Chains are actually the bedrock of Reinforcement Learning (RL). 

When you train an RL agent to navigate an environment, you are dealing with a Markov Decision Process (MDP). Whether you are teaching a model to play chess or analyzing how an AI agent might learn deceptive behaviors to maximize a reward, you are essentially watching it navigate a massive, complex Markov Chain where its actions influence the transition odds. Getting an intuitive feel for these memoryless transitions is step one in understanding how RL agents actually perceive their world.