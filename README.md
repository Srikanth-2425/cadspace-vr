import json
import os
import random
from datetime import datetime, timedelta

# List your downloaded .glb files here (e.g., from GrabCAD)
model_files = ['tank1.glb', 'pump1.glb', 'vessel1.glb']  # Add your filenames

os.makedirs("public/models", exist_ok=True)  # For Next.js

capacities = [1000, 5000, 10000, 15000]
diameters = [300, 600, 900]
pressures = [5, 10, 16]
materials = ['SS304', 'CS', 'SS316']

for i, filename in enumerate(model_files):
    metadata = {
        "id": f"CAD-{i+1}",
        "name": random.choice(["Storage Tank", "Centrifugal Pump", "Pressure Vessel"]),
        "capacity": random.choice(capacities),
        "diameter_mm": random.choice(diameters),
        "pressure_bar": random.choice(pressures),
        "material": random.choice(materials),
        "tags": random.sample(["ASME", "nozzles=4", "vertical"], 2),
        "last_updated": (datetime.now() - timedelta(days=random.randint(0, 30))).isoformat(),
        "gltf": f"models/{filename}"
    }
    # Save JSON next to GLB
    with open(f"public/models/{filename.replace('.glb', '.json')}", "w") as f:
        json.dump(metadata, f, indent=2)
    # Copy GLB to public/models
    if os.path.exists(filename):
        os.rename(filename, f"public/models/{filename}")
    print(f"Generated: {metadata['name']}")

print("All metadata ready! Commit and push.")# cadspace-vr
VR-Integrated Collaborative CAD Search Bot 
