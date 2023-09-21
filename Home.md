The objective of the project is to calculate the duration of how long a person lived based on his age. the duration should be calculated in different time units like months, weeks, days, hours, minutes, and seconds. the input to the application is the age of a person and the output is expected to calculate the duration of the time he lived in different time units as selected by the user.

Ans - 

from datetime import datetime

def calculate_duration(age, unit):
    
    # Get the current date and time
    
    now = datetime.now()

    # Calculate the birth date based on the age provided
    birth_date = now.replace(year=now.year - age)

    # Calculate the duration between the birth date and current date
    duration = now - birth_date

    if unit == "months" or unit == "mon":
        # Calculate the number of months (assuming 30 days per month)
        return duration.days // 30
    elif unit == "weeks" or unit == "w":
        # Calculate the number of weeks
        return duration.days // 7
    elif unit == "days" or unit == "d":
        # Return the number of days
        return duration.days
    elif unit == "hours" or unit == "h":
        # Return the number of hours
        return duration.total_seconds() // 3600
    elif unit == "minutes" or unit == "min":
        # Return the number of minutes
        return duration.total_seconds() // 60
    elif unit == "seconds" or unit == "s":
        # Return the number of seconds
        return duration.total_seconds()

def main():
    
    # Get the age of the person from the user
    age = int(input("Enter the age of the person: "))

    # Get the desired time unit from the user
    unit = input("Enter the desired time unit (months/weeks/days/hours/minutes/seconds): ")

    # Calculate the duration
    duration = calculate_duration(age, unit)

    # Print the result
    print(f"The person has lived for approximately {duration} {unit}.")

if __name__ == "__main__":
    
    main()