# ==========================================
#       NATURE INFORMATION SYSTEM
# ==========================================

def show_information():
    print("\n================================")
    print("      🌿 NATURE INFORMATION")
    print("================================")

    print("\n1. Trees")
    print("2. Animals")
    print("3. Water")
    print("4. Air")
    print("5. Biodiversity")
    print("6. Exit")


while True:
    show_information()

    choice = input("\nEnter your choice: ")

    if choice == "1":
        print("\n🌳 TREES")
        print("Trees provide oxygen, shade, fruits, and shelter.")
        print("They also help reduce soil erosion and support wildlife.")

    elif choice == "2":
        print("\n🐘 ANIMALS")
        print("Animals are an important part of nature.")
        print("They help maintain balance in ecosystems.")

    elif choice == "3":
        print("\n💧 WATER")
        print("Water is essential for humans, animals, and plants.")
        print("We should avoid wasting and polluting water.")

    elif choice == "4":
        print("\n🌬️ AIR")
        print("Clean air is necessary for all living organisms.")
        print("Planting trees can help improve air quality.")

    elif choice == "5":
        print("\n🌎 BIODIVERSITY")
        print("Biodiversity means the variety of plants, animals, and")
        print("other living organisms found in nature.")

    elif choice == "6":
        print("\nThank you for learning about nature! 🌿")
        break

    else:
        print("\n❌ Invalid choice. Please enter a number from 1 to 6.")
