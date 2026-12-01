### AI Usage Appendix

I used **ChatGPT and Claude** throughout this assignment to support brainstorming, coding, learning, and debugging.

First, I used ChatGPT to brainstorm analytical ideas, discuss different approaches, and understand concepts such as data leakage and machine learning. I also asked it to explain Python and SQL code in simpler terms when I did not understand certain parts. I mainly used Claude to help write, organize, simplify, and debug the code in my notebooks.

AI did not always provide completely correct answers. For example, during the development of Part 3, the original weather feature used weather data from the same hour as the prediction. I realized this could introduce data leakage because that hour might not have finished when the prediction was made. After discussing the issue with ChatGPT, I asked Claude to change the code to use the last fully completed hour instead. We then checked the updated feature to make sure it did not use future information.

To check the code and results, I reviewed the logic, ran the code, and checked the outputs. I also used validation checks, compared row counts before and after data processing, checked for duplicate or missing records, and tested whether future information affected prediction features. For machine learning, I used separate training, validation, and test datasets to evaluate model performance.

Overall, AI helped me work more efficiently and understand technical concepts, but I remained responsible for reviewing the code, checking the results, and making the final decisions.
