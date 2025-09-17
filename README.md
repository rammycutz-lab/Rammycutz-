# Rammycutz-
const mongoose = require('mongoose');  const BookingSchema = new mongoose.Schema({   customerName: String,   barberName: String,   date: String,   time: String,   paid: { type: Boolean, default: false },   paymentAmount: Number,   review: {     rating: Number,     comment: String   } });  module.exports = mongoose.model('Booking', BookingSchema);
