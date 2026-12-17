# LaTRAM

**Latent Memory for Cross-Task Experience Reuse in Frozen LLM Agents**  
AAAI 2027 · Zhenan Wang, Xvzhao Liu, Xinchen Yang, and Li Ruan · Beihang University

LaTRAM lets a language agent reuse experience from earlier tasks while keeping its model weights frozen. After a task, it stores latent representations of state transitions together with their outcomes. At each new decision, it retrieves records that match the current state and uses them to guide action selection when the match is reliable.

The paper evaluates LaTRAM on ALFWorld, TravelPlanner, WebShop, and EB-ALFRED.

## Code availability

The implementation has not yet been uploaded to this repository.
