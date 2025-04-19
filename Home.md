Welcome to the map wiki!
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");
const twilio = require("twilio");
const http = require("http");
require("dotenv").config();

const { Server } = require("socket.io");

const app = express();
app.use(cors());
app.use(express.json());
const MONGO_URI = "mongodb+srv://@cluster0.ugd7z.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0";
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: "*" } });
mongoose.set('strictQuery',false);
mongoose.connect(process.env.MONGO_URI)
  .then(() => console.log("✅ MongoDB Connected"))
  .catch((err) => console.error("❌ MongoDB Error:", err));

// Schema for Blood Banks
const BloodBankSchema = new mongoose.Schema({
  name: String,
  latitude: Number,
  longitude: Number,
  bloodTypesAvailable: [String],
});

// Schema for Donors (With Live Location Tracking)
const DonorSchema = new mongoose.Schema({
  name: String,
  phoneNumber: String,
  bloodType: String,
  location: { type: { type: String, default: "Point" }, coordinates: [Number] },
});

DonorSchema.index({ location: "2dsphere" });

const BloodBank = mongoose.model("BloodBank", BloodBankSchema);
const Donor = mongoose.model("Donor", DonorSchema);

// **1️⃣ Fetch Nearby Blood Banks**
app.get("/api/bloodbanks", async (req, res) => {
  const { lat, lng } = req.query;
  const bloodBanks = await BloodBank.aggregate([
    {
      $geoNear: {
        near: { type: "Point", coordinates: [parseFloat(lng), parseFloat(lat)] },
        distanceField: "distance",
        spherical: true,
      },
    },
    { $sort: { distance: 1 } },
  ]);
  res.json(bloodBanks);
});

// **2️⃣ Send SMS Alert to Nearby Donors**
const twilioClient = new twilio(process.env.TWILIO_SID, process.env.TWILIO_AUTH_TOKEN);
const twilioNumber = process.env.TWILIO_PHONE;

app.post("/api/send-alert", async (req, res) => {
  const { bloodType, latitude, longitude } = req.body;

  const nearbyDonors = await Donor.find({
    bloodType,
    location: {
      $near: {
        $geometry: { type: "Point", coordinates: [longitude, latitude] },
        $maxDistance: 5000,
      },
    },
  });

  if (nearbyDonors.length === 0) {
    return res.json({ message: "No donors found nearby." });
  }

  nearbyDonors.forEach((donor) => {
    twilioClient.messages.create({
      body: `Urgent! A nearby hospital needs ${bloodType} blood. Please donate!`,
      from: twilioNumber,
      to: donor.phoneNumber,
    });
  });

  res.json({ message: "Alerts sent successfully!" });
});

// **3️⃣ Real-Time Donor Tracking**
let activeDonors = [];

io.on("connection", (socket) => {
  socket.on("updateLocation", (donorData) => {
    activeDonors = activeDonors.filter((donor) => donor.id !== donorData.id);
    activeDonors.push(donorData);
    io.emit("donorsUpdated", activeDonors);
  });

  socket.on("disconnect", () => {
    activeDonors = activeDonors.filter((donor) => donor.id !== socket.id);
    io.emit("donorsUpdated", activeDonors);
  });
});

server.listen(5000, () => console.log("🚀 Server running on port 5000"));