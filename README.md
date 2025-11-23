# Hotel-Booking-Cancellation-Analysis

### Business Problem Statement
In Recent Times, Hotel and Resort Industry Have seen some high rate of hotel booking cancellation.The Hotel and Resort Industry faces huge consequences as a result of higher cancellation rate which leady to decrease in revenue and less than ideal use of hotel rooms. The primary goal is to increase their efficiency in generating revenue and for to give them key usefull insights to help them address the problem.

### Key Insights and Findings

Based on the analysis, here are the key insights and findings from the dataset:

- **Higher Cacellation Rate** : The 37.13% overall cancellation rate represents a significant threat to potential revenue of Hotel Booking Industry.

- **Pricing Impact (ADR)**: The analysis shows a critical pattern which is canceled bookings consistently have a higher mean Average Daily Rate (ADR) than non-canceled bookings over time. This suggests that customers are more likely to cancel their more expensive and high-value reservations.

- **Peak Season Loss**: The months of August, July, and May show the highest total value (cumulative ADR) of lost bookings, making them the most critical periods for revenue protection

- **Market Segment Focus**:
     The Online Travel Agent (TA) segment is the primary source of both overall bookings and cancellations, contributing 46.97% of all canceled reservations.
     The Group segment is the second-largest contributor to cancellation volume, accounting for 27.40% of all canceled bookings.



### Suggestions

- Cancellation rates depend on hotel pricing. To prevent reservation cancellations, hotels should re-evaluate their pricing strategies. This could involve lowering the price for specific hotels based on their location.

 - Hotels should offer specific discounts to customers during Peak Seasons to lower hotel cancellation rates

 - As the Ratio of Cancellations and non Cancellations of Resort Hotel is higher than City Hotels, so the Resort Hotels need to focus more on providing facilities with reasonable cost.

 - Since the ratio of cancellations to non-cancellations is higher for Resort Hotels than for City Hotels, Resort Hotels need to focus more on providing attractive facilities at a reasonable cost.

 - As cancellations are highest in the month of January, hotels should focus more on marketing campaigns with reasonable prices during this time to increase revenue.

 - Add  a cancellation fees for bookings made during peak months or those with a high ADR in the policies.

 - Collaborate with Online Travel Agents (OTAs) to offer non-refundable rate incentives or tiered loyalty programs. This will encourage booking commitment and reduce last-minute cancellations from this high-volume channel.

## Dataset  
**Hotel Booking Dataset**
: This dataset contains 119390 observations for a City Hotel and a Resort Hotel. Each observation represents a hotel booking between the 1st of July 2015 and 31st of August 2017, including booking that effectively arrived and booking that were canceled.

## Tools and Technologies

* **Python:** The core programming language for the analysis.
* **Pandas:** Used for data manipulation and cleaning.
* **NumPy:** Utilized for numerical operations.
* **Matplotlib:** Employed for creating static visualizations.
* **Seaborn:** Used for generating aesthetically pleasing statistical plots.

## How to Run the Notebook

To replicate this analysis, follow these simple steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Sonuku4564/Hotel-Booking-Cancellation-Analysis.git

    ```
2.  **Navigate to the project directory:**
    ```bash
    cd Hotel-Booking-Cancellation-Analysis
    ```
3.  **Install the required libraries:**
    ```bash
    pip install pandas numpy matplotlib seaborn jupyter-notebook
    ```
4.  **Launch Jupyter Notebook:**
    ```bash
    jupyter notebook "Hotel_Booking_Analysis"
    ```
5.  Open the `Hotel_Booking_Analysis.ipynb` file in your browser and run the cells sequentially to see the analysis.

## License

This project is licensed under the MIT License.
