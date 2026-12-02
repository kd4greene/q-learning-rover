# Teaching a Rover to Navigate with Q-Learning

A simulated rover moves on a grid, facing one of 8 directions, and gets a reward only when it reaches its goal. Using **tabular Q-learning**, it learns a driving policy from trial and error alone.

📓 [Notebook](q_learning_rover.ipynb)

## Approach
1. **Random policy** to test the simulator and log transitions
2. **Q-learning with random exploration:** 32 rollouts × 1,024 steps, with one Bellman update per step (γ = 0.9)
3. **ε-greedy exploration** (25% random) to focus learning on promising states
4. **Greedy policy extraction:** a learned policy covering **1,710 visited states**
5. **Trained a stronger policy,** scored against the optimal value from each starting state

**Engineering note:** rewards are sparse (one per episode), so rollouts end at the reward to save compute, but only after the final Q-update.

**Skills:** reinforcement learning · Q-learning · exploration strategies · sparse rewards

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
