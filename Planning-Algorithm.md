import os
import time

score = 0

# Greeting
print("What is your name?")
str_userName = input() 
print(f"Nice to meet you {str_userName}") 
print("today were gonna test your iq about New Zealand")

# question 1:
print()
print("question no.1: What is the capital city of New Zealand? ")
Answer_1 = input("a.Auckland b.Wellington c.Christchurch d)Taranaki ")
 
if Answer_1.strip().lower() == "b" . lower():
     score += 1
     print("correct!")
     print("score: ", score)
else:
     print("incorrect! The correct answer is b.Wellington.")
     print("score: ", score)
         
time.sleep(2)
         
# question 2:
print()
print("question no.2 Which native bird is known for being unable to fly? ")
Answer_2 = input("a) Takahe b) Kākāpō c) Kiwi d) All of the above ")

if Answer_2.strip().lower() == "c" . lower():
    score += 1
    print("correct!")
    print("score: ", score)
else:
    print("incorrect! The correct answer is a.Kiwi")
    print("score: ", score)

time.sleep(2)

# question 3:
print()
print("question no.3: What is the highest mountain in New Zealand?")
Answer_3 = input("a) Mount Ngauruhoe b) Mount Taranaki c) Mount Ruapehu d) Mount Cook ")

if Answer_3.strip().lower() == "d" . lower():
    score += 1
    print ("correct!")
    print("score: ", score)
else:
    print("incorrect! The correct answer is a Mount cook")
    print("score: ", score)
time.sleep(2)

# question 4:
print()
print("question no.4: What is the name of the longest river in New Zealand?")
Answer_4 = input("a) Waikato River b) Clutha River c) Waitaki River d) Wairau River ")
if Answer_4.strip().lower() == "a" . lower():
    score += 1
    print("correct")
    print("score: ", score)
else:
    print("incorrect! the correct answer was a) Waikato River")
    print("score: ", score)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
time.sleep(2)

# question 5:
print()
print("question no.5: What is the name of the Māori language spoken in New Zealand?")
answer_5 = input("a) Tongan b) Te Reo Māori c) Fijian d) Samoan ")
if answer_5.strip().lower() == "b" . lower():
    score += 1
    print("correct")
    print("score: ", score)
else:
     print("incorrect! the correct answer is b) Te Reo Māori")
     print("score: ", score)

time.sleep(2)

# question 6:
print()
print("question no.6:  In which sport did New Zealand win the 2019 World Cup?")
answer_6 = input ("a) Cricket b) Rugby  c) Netball d) Football ")
if answer_6.strip().lower() == "b" .lower():
    score += 1
    print("correct")
    print("score: ", score)
else:
     print("incorrect! the correct answer was b) rugby")
     print("score: ", score)

#final message
print("")
if score <= 1:
    print("Your total score is:", score, "- You're bad!")
elif score == 2:
    print("Your total score is:", score, "- You did ok.")
elif score == 3:
    print("Your total score is:", score, "- Your halfway there")
elif score == 4:
    print("Your total score is:", score, "- not bad but not good enough")
elif score == 5:
    print("Your total score is:", score, "- so close!")
elif score == 6:
    print("Your total score is:", score, "- good job and don't come back!")