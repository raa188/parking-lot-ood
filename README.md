# Design Parking Lot OOD: Which Classes Do You Actually Need, What Changes With Multiple Floors, and How Much Code Is Enough? (Runnable Python Skeleton Inside)

For most versions of this interview question, the answer is three classes, two enums, and one habit that matters more than either: clarify the scope before you write a single line of code. A vehicle enters, the lot searches for an available compatible spot, and parks the vehicle there; when nothing fits, it reports that. Everything else (floors, tickets, payment, concurrency) is a follow-up you name but don't build in round one.

This post gives you the scope questions worth asking out loud, a complete runnable Python skeleton, the common variants of the problem and how each one changes the design, and the follow-up list interviewers usually pull from next.

> **Quick take:** the skeleton below is free to use as-is. If you want structured practice on more problems like this one, AlgoMonster's Pro plan includes a dedicated **Low-Level Design course** covering OOD rounds, alongside its algorithm pattern library. Per an October 2026 check of its subscribe page, Pro runs **$99/year** and a lifetime plan sits at **$189**; independent reviews quote different figures because the product runs frequent promotions, so confirm the live number before paying. 👉 [See AlgoMonster's current Pro pricing](https://algo.monster/subscribe?fpr=li69)

## Plans at a glance

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free tier | Flowchart access, limited AI assistant usage, community support; templates, company question banks, and most lessons are locked | $0 | — | [Start on the free tier](https://algo.monster?fpr=li69) |
| Pro (annual) | All Pro content: Core Patterns, ~48 templates, 300 curated problems, company question banks, AI Coding Interview practice, Low-Level Design, Foundation, LLM Fundamentals, Agentic Workflows, plus free updates | $99/yr (shown as roughly $8.25/mo) | Annual | [Open Pro annual](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Same content as annual Pro, one payment (listed against a $378 price in the October 2026 check) | $189 | One-time | [Open Pro lifetime](https://algo.monster/subscribe?fpr=li69) |

Two honest caveats. Third-party reviews have quoted $149/yr and $459 for lifetime within the same year, which tells you pricing moves around often enough that you should reconfirm it on the subscribe page rather than trust any single article. And specialized courses built with external partners, such as Quant SWE Interview Prep, are sold separately from both Pro tiers.

## Step 1: Ask the scope questions before writing a class

The problem statement you'll hear sounds like this: design a simple parking lot system that accepts incoming vehicles, supports at least two vehicle types (cars and trucks), has parking spots where each spot supports one vehicle type, assigns an available compatible spot on entry, and reports when no spot can be assigned.

Before drawing anything, ask these five questions. Interviewers consistently rate this step, and skipping it is the most common way strong coders still fail this round:

1. Which **vehicle types** should this version support?
2. Does each **spot** support exactly one vehicle type, or can some vehicles use multiple spot types?
3. Does the lot have **floors**, or can we model it as one flat collection of spots?
4. Should the system handle **vehicle entry only**, or exit as well?
5. Do we need **tickets and payment** now, or are those follow-ups?

For a beginner version, the cleanest scope is: cars and trucks only, one flat collection of spots, assign the first available compatible spot, strict matching between vehicle type and spot type, entry only, and return `None` (or an equivalent) when no spot fits. That scope produces a design small enough to finish in the interview.

## The three classes and two enums

### `VehicleType`

python
class VehicleType(Enum):
    CAR = "car"
    TRUCK = "truck"


The enum exists to stop `"Car"`, `"car"`, and `"truck "` from floating around the system as arbitrary strings. When someone asks why you didn't just use strings, this is the answer.

### `SpotState`

python
class SpotState(Enum):
    AVAILABLE = "available"
    OCCUPIED = "occupied"


This makes a spot's status explicit instead of inferring it from whether `current_vehicle` is `None`.

### `Vehicle`

python
class Vehicle:
    def __init__(self, license_plate: str, vehicle_type: VehicleType) -> None:
        self.license_plate = license_plate
        self.vehicle_type = vehicle_type


Its responsibility is deliberately tiny: store the license plate and the vehicle type.

### `ParkingSpot`

python
class ParkingSpot:
    def __init__(self, spot_id: str, allowed_vehicle_type: VehicleType) -> None:
        self.spot_id = spot_id
        self.allowed_vehicle_type = allowed_vehicle_type
        self.state = SpotState.AVAILABLE
        self.current_vehicle = None

    def is_fit(self, vehicle: Vehicle) -> bool:
        return (
            self.state == SpotState.AVAILABLE
            and self.allowed_vehicle_type == vehicle.vehicle_type
        )

    def park(self, vehicle: Vehicle) -> None:
        self.current_vehicle = vehicle
        self.state = SpotState.OCCUPIED


A spot knows what vehicle type it accepts, whether it's available, and it owns the fit decision. The key method is `is_fit()`, which bundles two checks: the spot is available, and the spot accepts this vehicle type. Keeping both checks in one place is what makes the lot's job trivial.

### `ParkingLot`

python
class ParkingLot:
    def __init__(self) -> None:
        self.spots = []

    def add_spot(self, spot: ParkingSpot) -> None:
        self.spots.append(spot)

    def assign_spot(self, vehicle: Vehicle):
        for spot in self.spots:
            if spot.is_fit(vehicle):
                spot.park(vehicle)
                return spot
        return None


The lot stores all spots and assigns one. `assign_spot()` loops through the spots, asks each whether it fits, parks the vehicle in the first match, and returns it; if nothing matches, it returns `None`. The lot never inspects a spot's internals, it just delegates. That separation is the whole point of the exercise.

## Run it and check the output

python
if __name__ == "__main__":
    lot = ParkingLot()
    lot.add_spot(ParkingSpot("A1", VehicleType.CAR))
    lot.add_spot(ParkingSpot("B1", VehicleType.TRUCK))

    car = Vehicle("ABC123", VehicleType.CAR)
    truck = Vehicle("TRK999", VehicleType.TRUCK)
    second_car = Vehicle("XYZ888", VehicleType.CAR)

    car_spot = lot.assign_spot(car)
    truck_spot = lot.assign_spot(truck)
    second_car_spot = lot.assign_spot(second_car)

    print(car_spot.spot_id if car_spot else "No spot for car")
    print(truck_spot.spot_id if truck_spot else "No spot for truck")
    print(second_car_spot.spot_id if second_car_spot else "No spot for second car")


Expected result: the first car parks in `A1`, the truck parks in `B1`, and the second car gets no spot, because the only car spot is already occupied. Notice what the strict matching assumption costs you: if the lot had a free truck spot and no free car spot, a car still can't take it. Whether that's correct depends entirely on the assumptions you confirmed in step 1, which is exactly why you confirm them first.

## Same problem, different assumptions, different design

This question circulates in at least three flavors, and the version you get changes the design substantially:

- **The simplified version above:** two vehicle types, one flat collection of spots, exact matching, entry only. Three classes suffice.
- **The CC150 / LaiCode version:** a lot with *n* levels, *m* rows per level, *k* spots per row; motorcycles, cars, and buses; three spot categories (motorcycle, compact, large). Here you likely need a vehicle hierarchy and a level abstraction, and the fit check stops being exact type matching. A bus, in the classic setup, may occupy several consecutive large spots, so `is_fit` becomes a capacity-and-contiguity question.
- **The multi-floor + ticket version:** the system has *n* floors with *m* spots each, and drivers take a parking ticket on entry. The moment a ticket exists, an exit flow exists, and payment usually comes with it. Your design grows a `Ticket` class and a floor-level lookup.

Say which version you're solving before you code. Answering the CC150 layout while your interviewer meant the two-type version wastes the whole slot.

## The follow-ups, and which ones to skip in round one

Once your basic version works, expect questions along these lines:

- add **parking floors**
- add **tickets**
- add a `release()` method for vehicles leaving
- add **payment**
- handle **concurrent requests** from multiple gates

None of these need to appear in your first answer. What you should do is name them: "If we added exits I'd put a `release()` on the spot; if two gates could grab the same spot at once, I'd need to make the assign step atomic." Naming the concurrency problem (two gates racing for the same spot) and a direction (serialize the assignment, or lock the spot while parking) shows you see past the toy version without sinking ten minutes into code the interviewer didn't ask for.

## A 60-second explanation you can say out loud

Practice delivering this in one breath after you finish coding:

"I modeled the vehicle entering with `Vehicle`, one spot and its state with `ParkingSpot`, and the whole lot with `ParkingLot`. When a vehicle arrives, `assign_spot()` walks the spots, asks each one whether it fits the vehicle, parks in the first match, and returns that spot; if none fit, it returns `None`. The fit logic lives on the spot itself, so the lot stays dumb and the rules stay in one place."

That last sentence is the part interviewers remember, because it shows the classes map to the problem's nouns and each one has a single job.

## Why the toy problem is the easy part

Real parking lot design is a genuine optimization problem, which is partly why interviewers like it as a domain. A standard stall is 9 by 19 feet, two-way traffic lanes need at least 24 feet, perimeter circulation roads 30 feet, and engineers choose among 45-, 60-, and 90-degree stall angles depending on turnover: 90-degree parking has the highest capacity but the hardest maneuvering, so it suits all-day employee lots rather than a fast-food drive-in.

The optimization runs deeper than that. A 2026 arXiv paper modeled lot layout as a mixed-integer program with a branch-and-cut algorithm and tested it on 325 real parking lots in New York City; one-way lane configurations fit 18.63% more vehicles on average than two-way ones. An earlier study of 177 real lots in Jena, Germany found manually designed lots typically hold about 25% fewer stalls than MIP-optimized ones. Your interview question is the extreme abstraction of that: the geometry is fixed, and only the assignment logic remains.

## FAQ

**Is this a system design question or an OOD question?** It's an OOD / low-level design question. You're designing classes and their responsibilities, not servers and caches. That's also why pattern-based platforms separate it from algorithm prep: AlgoMonster, for instance, puts OOD under its Low-Level Design course rather than inside its Core Patterns library.

**How much code is enough?** The skeleton above is roughly 90 lines including the demo. If you can't reproduce something that size from memory in one pass, type it out a few times; fumbling on `is_fit` or the assign loop burns time you'll want for follow-ups.

**Should I build payment or concurrency in the first answer?** No. List them as follow-ups and move on, unless the interviewer explicitly redirects you there.

## The decision rule

If your interview is this week and this specific problem is the gap, the skeleton, the scope questions, and the spoken explanation above are enough. Write it from memory once tonight and once tomorrow. If you keep running into new question shapes and want the patterns catalogued for you, AlgoMonster organizes practice around reusable templates and includes the Low-Level Design course in both paid plans; just confirm the live price on the subscribe page first, since promotions change the number often. 👉 [Check AlgoMonster's plans](https://algo.monster?fpr=li69)
