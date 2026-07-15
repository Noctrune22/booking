"use client";  
  
import React, { useState } from 'react';  
import { Star, ShieldCheck, MapPin, Car, Leaf, Compass, Utensils, X, CheckCircle } from 'lucide-react';  
  
// --- MOCK DATA DATABASE ---  
// Data ini mensimulasikan apa yang akan ditarik dari Supabase/PostgreSQL  
const MOOD_CATEGORIES = [  
  { id: 'nature', name: 'Hidden Nature', icon: <Leaf className="w-5 h-5" /> },  
  { id: 'culture', name: 'Cultural Immersion', icon: <Compass className="w-5 h-5" /> },  
  { id: 'culinary', name: 'Culinary Heritage', icon: <Utensils className="w-5 h-5" /> },  
];  
  
const LOCAL_EXPERTS = [  
  {  
    id: 1,  
    name: "Bli Weren",  
    expertise: ["Hidden Nature", "Photography"],  
    bio: "Spesialis rute tersembunyi. Saya akan membawa Anda melewati jalur yang tidak ada di peta standar dan memandu sesi foto bergaya street-raw di sepanjang perjalanan.",  
    vehicle: "Jeep Wrangler Rubicon (Matte Black, Setir Kanan, Red 'Rubicon' Lettering)",  
    licensePlate: "DK 805 WRN",  
    features: ["Rugged Off-Road Tires", "Visible Hood Latches"],  
    rating: 4.9,  
    reviews: 128,  
    isVerified: true,  
    // Deskripsi alt text memandu gaya estetika visual: RAW iPhone-style vertical portrait,   
    // pria muda dengan messy hair rapi, wajah sedikit bulat & pipi sedikit tembam, kemeja oversize coklat, jam tangan Citizen Classic.  
    imageUrl: "https://images.unsplash.com/photo-1544168190-79c17527004f?auto=format&fit=crop&q=80&w=400&h=600",  
    price: 450000,  
    umkmPartner: "Warung Kopi Hutan Batur & Pengrajin Kayu Kintamani"  
  },  
  {  
    id: 2,  
    name: "Pak Made",  
    expertise: ["Cultural Immersion", "History"],  
    bio: "Tumbuh di sekitar keraton, saya akan menceritakan filosofi setiap ukiran pura dan membawa Anda makan siang di dapur tradisional warga lokal.",  
    vehicle: "Toyota Innova Zenix (White, Comfort Edition)",  
    licensePlate: "DK 1922 AB",  
    features: ["Family Friendly", "Spacious"],  
    rating: 4.8,  
    reviews: 95,  
    isVerified: true,  
    imageUrl: "https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?auto=format&fit=crop&q=80&w=400&h=600",  
    price: 350000,  
    umkmPartner: "Pasar Seni Tradisional Sukawati"  
  }  
];  
  
// --- KOMPONEN UTAMA ---  
export default function LocalBridgeBali() {  
  const [selectedMood, setSelectedMood] = useState('nature');  
  const [selectedDriver, setSelectedDriver] = useState<any>(null);  
  const [isBooking, setIsBooking] = useState(false);  
  const [bookingSuccess, setBookingSuccess] = useState(false);  
  
  // Filter logika  
  const filteredDrivers = LOCAL_EXPERTS.filter(driver =>   
    selectedMood === 'nature' ? driver.expertise.includes('Hidden Nature') :  
    selectedMood === 'culture' ? driver.expertise.includes('Cultural Immersion') :  
    driver.expertise.includes('Culinary Heritage')  
  );  
  
  const handleBookingSubmit = (e: React.FormEvent) => {  
    e.preventDefault();  
    setIsBooking(true);  
    // Simulasi API Call ke Backend/Supabase  
    setTimeout(() => {  
      setIsBooking(false);  
      setBookingSuccess(true);  
    }, 1500);  
  };  
  
  return (  
    <div className="min-h-screen bg-stone-50 font-sans text-stone-800">  
        
      {/* 1. HERO SECTION (Scrollytelling & Discovery) */}  
      <header className="relative w-full h-[70vh] flex items-center justify-center overflow-hidden">  
        <div className="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1537996194471-e657df975ab4?auto=format&fit=crop&q=80')] bg-cover bg-center" />  
        <div className="absolute inset-0 bg-stone-900/40 backdrop-blur-[2px]" />  
          
        <div className="relative z-10 text-center px-4 max-w-3xl flex flex-col items-center">  
          <span className="text-emerald-300 font-semibold tracking-wider text-sm uppercase mb-4 shadow-sm">  
            LocalBridge Bali  
          </span>  
          <h1 className="text-4xl md:text-6xl font-bold text-white mb-6 leading-tight">  
            Temukan Bali Melalui <br className="hidden md:block"/> Mata Warga Lokal.  
          </h1>  
          <p className="text-stone-200 text-lg md:text-xl mb-10 max-w-xl">  
            Bukan sekadar menyewa kendaraan. Kami menghubungkan Anda dengan Local Experts untuk petualangan yang otentik dan berdampak.  
          </p>  
            
          {/* Mood Selector UI */}  
          <div className="bg-white/10 backdrop-blur-md p-2 rounded-full flex gap-2 border border-white/20">  
            {MOOD_CATEGORIES.map(mood => (  
              <button  
                key={mood.id}  
                onClick={() => setSelectedMood(mood.id)}  
                className={`flex items-center gap-2 px-6 py-3 rounded-full transition-all duration-300 ${  
                  selectedMood === mood.id   
                  ? 'bg-emerald-600 text-white shadow-lg'   
                  : 'text-stone-200 hover:bg-white/20'  
                }`}  
              >  
                {mood.icon}  
                <span className="font-medium">{mood.name}</span>  
              </button>  
            ))}  
          </div>  
        </div>  
      </header>  
  
      {/* 2. MATCHING PHASE (Driver / Local Expert List) */}  
      <main className="max-w-6xl mx-auto px-4 py-20">  
        <div className="mb-12 text-center">  
          <h2 className="text-3xl font-bold text-stone-800 mb-4">Kurasi Expert Untuk Anda</h2>  
          <p className="text-stone-500">Berdasarkan ketertarikan Anda pada <span className="font-semibold text-emerald-600">{MOOD_CATEGORIES.find(m => m.id === selectedMood)?.name}</span></p>  
        </div>  
  
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2 gap-8">  
          {filteredDrivers.map(driver => (  
            <div key={driver.id} className="bg-white rounded-3xl shadow-sm border border-stone-200 overflow-hidden flex flex-col md:flex-row transition-all duration-300 hover:shadow-xl hover:-translate-y-1">  
                
              {/* Foto Profile dengan Estetika Vertical */}  
              <div className="relative w-full md:w-2/5 h-64 md:h-auto bg-stone-200">  
                <img   
                  src={driver.imageUrl}   
                  alt={driver.name}  
                  className="w-full h-full object-cover"  
                />  
                {driver.isVerified && (  
                  <div className="absolute top-4 left-4 bg-white/90 backdrop-blur-sm px-3 py-1.5 rounded-full flex items-center gap-1.5 shadow-sm">  
                    <ShieldCheck className="w-4 h-4 text-emerald-600" />  
                    <span className="text-xs font-bold text-emerald-700">Verified Local</span>  
                  </div>  
                )}  
              </div>  
  
              {/* Detail Info & Kendaraan */}  
              <div className="p-6 md:w-3/5 flex flex-col justify-between">  
                <div>  
                  <div className="flex justify-between items-start mb-2">  
                    <h3 className="text-2xl font-bold text-stone-800">{driver.name}</h3>  
                    <div className="flex items-center gap-1 bg-amber-50 px-2 py-1 rounded-lg">  
                      <Star className="w-4 h-4 text-amber-500 fill-amber-500" />  
                      <span className="text-sm font-bold text-amber-700">{driver.rating}</span>  
                    </div>  
                  </div>  
                    
                  <div className="flex flex-wrap gap-2 mb-4">  
                    {driver.expertise.map(skill => (  
                      <span key={skill} className="text-xs font-medium bg-emerald-50 text-emerald-700 px-2.5 py-1 rounded-md">  
                        {skill}  
                      </span>  
                    ))}  
                  </div>  
                    
                  <p className="text-stone-600 text-sm mb-6 leading-relaxed">  
                    "{driver.bio}"  
                  </p>  
                    
                  {/* Spesifikasi Kendaraan Detail */}  
                  <div className="bg-stone-50 rounded-xl p-4 mb-6 border border-stone-100">  
                    <div className="flex items-center gap-2 mb-2 text-stone-700 font-semibold">  
                      <Car className="w-4 h-4 text-stone-500" />  
                      <h4>Armada Kendaraan</h4>  
                    </div>  
                    <p className="text-sm text-stone-800 font-medium">{driver.vehicle}</p>  
                    <p className="text-xs text-stone-500 mt-1 uppercase tracking-wider">Plat: {driver.licensePlate}</p>  
                    <div className="flex gap-2 mt-2">  
                      {driver.features.map((feature, i) => (  
                        <span key={i} className="text-[10px] bg-stone-200 text-stone-600 px-2 py-0.5 rounded-sm">  
                          {feature}  
                        </span>  
                      ))}  
                    </div>  
                  </div>  
                </div>  
  
                <div className="flex items-center justify-between mt-auto">  
                  <div>  
                    <p className="text-xs text-stone-500">Mulai dari</p>  
                    <p className="text-lg font-bold text-emerald-600">Rp {driver.price.toLocaleString('id-ID')} <span className="text-sm font-normal text-stone-500">/ hari</span></p>  
                  </div>  
                  <button   
                    onClick={() => setSelectedDriver(driver)}  
                    className="bg-stone-900 text-white px-6 py-2.5 rounded-xl font-medium hover:bg-emerald-600 transition-colors"  
                  >  
                    Pesan Rute  
                  </button>  
                </div>  
              </div>  
            </div>  
          ))}  
        </div>  
      </main>  
  
      {/* 3. BOOKING MODAL (Transaksi & Transparansi UMKM) */}  
      {selectedDriver && (  
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-stone-900/60 backdrop-blur-sm">  
          <div className="bg-white rounded-3xl w-full max-w-lg overflow-hidden shadow-2xl animate-in fade-in zoom-in duration-200">  
              
            {/* Modal Header */}  
            <div className="bg-stone-50 p-6 border-b border-stone-200 flex justify-between items-center">  
              <h3 className="text-xl font-bold text-stone-800">Detail Perjalanan</h3>  
              <button onClick={() => { setSelectedDriver(null); setBookingSuccess(false); }} className="text-stone-400 hover:text-stone-800">  
                <X className="w-6 h-6" />  
              </button>  
            </div>  
  
            {bookingSuccess ? (  
              // Success State  
              <div className="p-10 text-center flex flex-col items-center">  
                <CheckCircle className="w-16 h-16 text-emerald-500 mb-4" />  
                <h4 className="text-2xl font-bold text-stone-800 mb-2">Pemesanan Berhasil!</h4>  
                <p className="text-stone-600 mb-6">Pesanan Anda telah diteruskan ke {selectedDriver.name} dan notifikasi telah dikirim ke UMKM mitra.</p>  
                <button   
                  onClick={() => { setSelectedDriver(null); setBookingSuccess(false); }}  
                  className="bg-emerald-600 text-white px-8 py-3 rounded-xl font-medium"  
                >  
                  Kembali ke Beranda  
                </button>  
              </div>  
            ) : (  
              // Booking Form  
              <div className="p-6">  
                <div className="flex items-center gap-4 mb-6">  
                  <img src={selectedDriver.imageUrl} alt={selectedDriver.name} className="w-16 h-16 rounded-full object-cover shadow-sm"/>  
                  <div>  
                    <h4 className="font-bold text-stone-800">{selectedDriver.name}</h4>  
                    <p className="text-sm text-stone-500">{selectedDriver.vehicle}</p>  
                  </div>  
                </div>  
  
                <div className="bg-emerald-50 rounded-xl p-4 mb-6 border border-emerald-100 flex items-start gap-3">  
                  <MapPin className="w-5 h-5 text-emerald-600 mt-0.5 shrink-0" />  
                  <div>  
                    <p className="text-sm font-semibold text-emerald-800 mb-1">Dampak Sosial UMKM</p>  
                    <p className="text-xs text-emerald-600 leading-relaxed">  
                      Rute ini sudah termasuk kunjungan dan pemberdayaan ekonomi langsung ke: <strong>{selectedDriver.umkmPartner}</strong>.  
                    </p>  
                  </div>  
                </div>  
  
                <form onSubmit={handleBookingSubmit} className="space-y-4">  
                  <div>  
                    <label className="block text-sm font-medium text-stone-700 mb-1">Tanggal Keberangkatan</label>  
                    <input type="date" required className="w-full px-4 py-2.5 rounded-xl border border-stone-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" />  
                  </div>  
                  <div>  
                    <label className="block text-sm font-medium text-stone-700 mb-1">Lokasi Penjemputan</label>  
                    <input type="text" required placeholder="Contoh: Hotel di Kuta Selatan..." className="w-full px-4 py-2.5 rounded-xl border border-stone-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" />  
                  </div>  
                    
                  <div className="pt-4 border-t border-stone-100 mt-6">  
                    <button   
                      type="submit"   
                      disabled={isBooking}  
                      className="w-full bg-stone-900 text-white py-3.5 rounded-xl font-medium text-lg hover:bg-emerald-600 transition-colors disabled:bg-stone-400 flex justify-center items-center gap-2"  
                    >  
                      {isBooking ? (  
                        <span className="animate-pulse">Memproses Koneksi...</span>  
                      ) : (  
                        `Konfirmasi & Bayar (Rp ${selectedDriver.price.toLocaleString('id-ID')})`  
                      )}  
                    </button>  
                    <p className="text-center text-xs text-stone-400 mt-3">Pembayaran aman. 100% uang muka didistribusikan ke lokal.</p>  
                  </div>  
                </form>  
              </div>  
            )}  
          </div>  
        </div>  
      )}  
    </div>  
  );  
}  
