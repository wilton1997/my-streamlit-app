import streamlit as st
import pandas as pd
import numpy as np

# Title of the app
st.title("🎈 Welcome to My Streamlit App")

# Description
st.write("This is a simple demo app created using **Streamlit**!")

# Add user input
name = st.text_input("Enter your name:")
age = st.number_input("Enter your age:", min_value=1, max_value=120)

# Button
if st.button("Submit"):
    st.success(f"Hello, {name}! You are {age} years old.")

# Show some data
st.subheader("📊 Example DataFrame")
data = pd.DataFrame({
    "Numbers": np.arange(1, 6),
    "Squares": np.arange(1, 6) ** 2
})
st.table(data)

# Chart
st.subheader("📈 Line Chart Example")
st.line_chart(data.set_index("Numbers"))
