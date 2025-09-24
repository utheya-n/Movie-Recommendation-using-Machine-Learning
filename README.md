Movie Recommendation System using Item-Based Filtering
This project is a movie recommendation system built using item-based collaborative filtering. This approach is ideal for recommending movies because movie data is relatively static, which means the model doesn't need to be updated as frequently as a user-based system.

Project Description
The system recommends movies by finding items (movies) that are similar to a target movie. This similarity is calculated based on user ratings. The model processes a dataset of movie ratings, identifies patterns, and recommends movies with similar rating patterns to a given movie.

Features
Item-Based Filtering: Recommends movies based on the similarity of user ratings between movies.

Data Filtering: Removes noise by filtering movies with less than 10 ratings and users who have rated less than 50 movies.

Sparsity Handling: Uses a Compressed Sparse Row (CSR) matrix to efficiently handle the large number of zeros in the rating data, saving memory and speeding up computations.

K-Nearest Neighbors (KNN): The model uses KNN with cosine distance to find the most similar movies.

User-Friendly Function: A simple Python function get_movie_recommendation() allows users to get a list of the top 10 recommended movies for any given movie title.

Technologies Used
Python

pandas for data manipulation

numpy for numerical operations

scipy for sparse matrix operations (csr_matrix)

sklearn for the NearestNeighbors model

matplotlib and seaborn for data visualization

How to Use
Clone the Repository:
git clone https://github.com/utheya-n/Movie-Recommendation-using-Machine-Learning.git
cd your-repo-name

Run the Code:
The recommendation logic is encapsulated in the get_movie_recommendation() function. You can run the script and call this function with any movie name to get recommendations.

Python

get_movie_recommendation('Iron Man')
This will output a pandas DataFrame containing the titles of the top 10 recommended movies and their calculated similarity distance.