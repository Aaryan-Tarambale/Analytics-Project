This project aims to predict passenger behavior at subway stations to better manage and forecast crowding levels. Using a Multinomial Logit Model (MLM), we analyzed how passengers make door-selection decisions (Door A or Door B) under various conditions.

We conducted a stated preference survey where respondents were presented with 12 choice sets, each containing two distinct scenarios. These scenarios varied based on factors such as:
	•	Crowding in front of the door
	•	Crowding inside the train
	•	Schedule of the next train
	•	Passenger demographics (age, group travel, etc.)

To enhance realism, each scenario included dynamically generated visualizations to help participants better perceive the conditions.

	•	Data Collection: Interactive survey built with Streamlit, integrated with Google Sheets for real-time data storage.
	•	Dashboard: A Streamlit-based analytics dashboard was developed to visualize response patterns and preliminary insights.
	•	Modeling: The collected data was used to train a Multinomial Logit Model (MLM) to predict passenger choices under varying crowding conditions.

The model helps in understanding passenger decision-making behavior, offering insights that can assist transit authorities in optimizing crowd management and improving passenger flow within subway stations.
