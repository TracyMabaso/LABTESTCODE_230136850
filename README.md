
# California Home Cost Forecasting Assignment

This task focuses on estimating housing costs in California through artificial intelligence. Artificial intelligence (AI) is a technique that lets machines understand patterns from information and make guesses. In this assignment, we apply two separate strategies to estimate prices: Basic Line Prediction and Tree-Based Group Estimator.

Basic Line Prediction is a straightforward approach that tries to draw a single straight path through the data points. This path helps forecast the cost of a home based on its details, like how many bedrooms it has or how old it is. The Tree-Based Group Estimator is a more advanced technique. It builds several decision trees and blends their guesses to improve accuracy. This method can detect more complicated trends in the information.

The information we use comes from the California Housing collection in the `scikit-learn` toolkit. This collection holds facts about many homes in California. Each home includes traits such as the average income of people living there, the number of rooms, the typical age of the home, the number of people in the neighborhood, and the position (latitude and longitude). The number we aim to estimate is the average home cost for each location.

Before teaching the models, we divide the information into two sections. One section, called the learning group, is used to train the model to guess home costs. The other section, called the checking group, is used to see if the model can make good guesses on fresh information. This step is key because we want to know if the model performs well with unfamiliar data.

First, we teach the Basic Line Prediction model. It studies the learning group and tries to find the best straight path that matches the prices. After training, we test the model using the checking group and figure out the Root Mean Squared Error (RMSE). RMSE is a value that shows how far the model’s guesses are from the actual home costs. A smaller RMSE means the guesses are closer to the real numbers.

Next, we teach the Tree-Based Group Estimator. This model works in a different way than Basic Line Prediction. It builds many decision trees, and each tree makes a guess. Then it mixes all the guesses to give one final result. This helps the model be more precise because it lowers errors from single trees. We also test this model on the checking group and find its RMSE.

When we look at the results, we often notice that the Tree-Based Group Estimator has a smaller RMSE than Basic Line Prediction. This means it guesses home costs more correctly. Basic Line Prediction is easier and quicker but might miss some patterns in the data. The Tree-Based Group Estimator is stronger because it can understand deeper links between traits.

To sum up, this assignment shows how to load a data collection, divide it into learning and checking groups, teach AI models, make guesses, and measure how well the models perform. We discovered that the Tree-Based Group Estimator usually gives better guesses for home costs than Basic Line Prediction. This assignment is a basic example of how AI can be used to estimate real-world values, like home costs, using information.

