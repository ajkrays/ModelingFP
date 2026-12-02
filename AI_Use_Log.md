# AI Use

Schematically, we can think of the project on four levels; across these four levels, AI had dramatically different involvement (for full details, see the full log).

## 1. Conceptual Implementation → What are we trying to accomplish?

- The FDA label plays a central role in helping consumers make healthy decisions through its label
    - Two of the most important factors of a label are its accessibility (how simple is it to apply for the average consumer) and relevance (how much information does it contain about health outcomes)
    - The label is just one way of describing diet, and we want to know whether this characterization is both discursively (simple) and predictively (informative) optimal
        - An FDA label can potentially be improved if we can provide a combination of nutrients that is more informative and also simpler
            - Suggestions need not be a complete overhaul but possibly a suggestion of recurring features
- Secondary conceptual premises
    - The FDA label mandates 13 non-calorie nutrients on its label, which is an arbitrary choice
        - In general, we would expect larger labels to contain more information, but is 13 features the point where informative gains are saturated?
            - Is the golden number more or less?
    - Discursively optimal and predictively optimal are apples and oranges, meaning that we would need to impose some sort of value judgement to choose what is best
        - What does the range of possibly optimal labels look like, depending on the weight we place on these orthogonal (yet generally conflicting) features?
        - Empirically, we often choose based on a saturation point, where gains in informativity diminish with increasing complexity; where would this "knee" appear?
            - What does this knee possibly tell us about current complexity and predictive capacity?
    - Predictive gains are generally framed in an unconditional setting, where we average across all people
        - However, an interesting follow-up question for any label is: where are informative gains concentrated based on demographics?

**Summary of AI Involvement**

- **NONE OF THESE IDEAS WERE MADE BY AI!**
    - Philosophically, we believe that this conceptual space is where human ingenuity remains essential
    - Reserving the conceptual aspect of a project exclusively to humans makes it significantly harder for the AI to reproduce
        - That is, these ideas are not what spews out of an LLM when you discuss nutritional labels, and this is what preserves the novelty

## 2. Statistical/Mathematical Implementation → How do we mathematically/statistically accomplish these outlined goals?

- Many of the goals outlined above require a step (sometimes multiple) to operationalize, and this operationalization can be further broken down into two levels (for the sake of brevity, I will provide an example of how these two phases would have looked for a single instance: the complexity and informativeness trade-off)
    - **Conceptual** → What mathematical objects should we associate with our desired objectives?
        - Example
            - Recall from the conceptual implementation, we wanted some sort of notion of discursive complexity and a notion of informativeness
                - We were the ones to associate informativeness with out-of-fold performance on a health outcome, and we were the ones to associate complexity with a penalty function that captured complexity
    - **Technical** → What does this association concretely look like?
        - For all of our supposed greatness, humans are not as inherently creative as we hope
            - For instance, we can only see three dimensions of physical space, and, broadly, these types of restrictions mean that humans really sample from a finite number of general patterns across all of our domains
                - No matter how supposedly novel your thinking may be, it is very likely reproduced and standardized somewhere
            - In a longer-form project, it may be worth trying to object to or influence the standard, but in a three-month window with an already ambitious scope, one must choose their battles
        - In this case, we generally bowed to what was pre-established
            - For parts of our project (especially simpler components), our learning in class was sufficient for concrete operationalization
            - For other parts of our project, the ambition exceeded course content
                - In a longer-form project, we would appeal to literature for every step, but this is not feasible here
                - Alternatively, we can ask AI to summarize the standard technique, but WE DID NOT take this technique for granted
                    - As an unwritten rule, a statistical technique could not be used until it was understood and explicitly tied back to a topic discussed in class and why it was insufficient
                        - For instance, GVIF is a generalization of VIF, where it can account for the dependence of dummies
        - Example
            - Recall that we decided on a penalty function that somehow captured the discursive complexity of predictors
                - In general, and with a sufficiently small feature set, Claude suggested that the typical implementation is to define a function that maps each of the 83 predictors to complexity scores
                    - The form of the penalty term resembles that of lasso, but with weighting dependent on complexity score
                - While I initially wanted a flat penalty (based on the presence of the feature or not), I eventually agreed with the standard technique
                    - My reasoning was that a feature is either on a label or it is not, so in practice its penalty behaves flatly
                    - However, this incentivizes unwanted behavior, such as models that perform well because they smuggle all their signal through a single complex predictor
                        - Should this model be equally penalized to a model that instead carries most of its signal through simpler predictors but happens to have secondary complex predictors?

**Summary of AI Involvement**

- Conceptual associations were largely reserved for us, with mathematical/statistical implementations being relied on only when material extended beyond the scope
    - Even in the latter case, a thorough attempt to explain the method (and possible alternatives) was leveraged before adoption

## 3. Code Implementation → How do we code these statistical/mathematical approaches?

- Not a single line of code was written by hand (like Prince)
    - However, three different measures were put in place
        - Claude was instructed to write code with no comments, meaning we had to annotate the code ourselves before writing the code
            - This manual annotation required us to actively engage with the code to understand how it was working
                - Before the code could run, we asked ourselves to log/predict what we expect certain validation statements or intermediate results to produce
        - Claude was never used within the IDE, only on browser
            - This sounds strange, but the gap places additional space between execution and AI
                - When I use integrated IDE and AI, it can lead to lower quality and prompt happy engagement
                - By splitting, there are several steps between output and code (changing tabs, copy and pasting)
                    - Increasing the cost incentivizes a little more thinking before executing
        - Claude was prompted to place statements, such as assert and prints, throughout code chunks
            - These outputs were interpreted by both users and Claude, giving us a double-check system
                - Example
                    - See the modeling notebook!

**Summary of AI Involvement**

- Code was entirely written by Claude, but manual annotation/prediction, IDE-Claude separation, and built-in assertions established a multi-layer verification process

## 4. Explanations → Why do our results look the way they do?

- We adopted a two-prong approach to explanations
    - After pivotal results, we allowed for at least two days to elapse before attempting to explain the results
        - The point was to encourage AI-free reasoning about why we saw what we saw
    - Once this period elapsed, I presented a rough draft of my explanation to Claude, which would critique it from a mathematical and plausibility perspective
        - At times, an explanation may have misinterpreted the mathematical result itself, which led to incorrect downstream reasoning
        - Other times, an explanation was largely sound, and Claude offered ways to bolster it by providing other instances or secondary reasons
            - When fundamentally different reasons were offered, an exhaustive conversation was had before adoption
                - This often led to contradictions
                - The final product was ALWAYS written by a human
- Example
    - Across all models, women saw predictive gains larger than men, and these gains could not be explained by qualitatively different relationships between diet and WtHR for the two groups
        - Instead, it suggested that men simply have less diet-WtHR signal than women
            - I originally suggested that this could be biological (different fat distributions and mediator effects of diet), but I also thought it may be behavior-related in the sense that men and women have different relationships with food, which may contribute to results in an observational study
                - Claude was able to refine my explanation by tying back the fact that a significant portion of the signal captured was through reverse causation (WtHR affecting diet choices)
                - Clinical studies suggest that women are more reactive to changes in body image, which may lead to stronger reverse causation in the group

**Summary of AI Involvement**

- Explanations were first sourced by humans and only secondarily augmented by AI
    - For portions that were significantly augmented by AI, rigorous discussion was had, and this often revealed contradictions or gaps in the original offered explanation
        - Finally, these explanations were transcribed in human words
