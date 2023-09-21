The objective of the project is to calculate the duration of how long a person lived based on his age. the duration should be calculated in different time units like months, weeks, days, hours, minutes, and seconds. the input to the application is the age of a person and the output is expected to calculate the duration of the time he lived in different time units as selected by the user.

Ans - 

from datetime import datetime

def calculate_duration(age, unit):
    now = datetime.now()
    birth_date = now.replace(year=now.year - age)
    duration = now - birth_date

    if unit == "months" or unit == "mon":
        return duration.days // 30
    elif unit == "weeks" or unit == "w":
        return duration.days // 7
    elif unit == "days" or unit == "d":
        return duration.days
    elif unit == "hours" or unit == "h":
        return duration.total_seconds() // 3600
    elif unit == "minutes" or unit == "min":
        return duration.total_seconds() // 60
    elif unit == "seconds" or unit == "s":
        return duration.total_seconds()

def main():
    age = int(input("Enter the age of the person: "))
    unit = input("Enter the desired time unit (months/weeks/days/hours/minutes/seconds): ")

    duration = calculate_duration(age, unit)

    print(f"The person has lived for approximately {duration} {unit}.")

if __name__ == "__main__":
    main()