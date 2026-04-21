import { useEffect, useState } from "react";
import { MapContainer, TileLayer, CircleMarker, Popup, Marker } from "react-leaflet";
import L from "leaflet";
import "leaflet/dist/leaflet.css";

import { initializeApp } from "firebase/app";
import { getDatabase, ref, onValue, runTransaction } from "firebase/database";

// 🔥 Firebase config
const firebaseConfig = {
  apiKey: "SUA_API_KEY",
  authDomain: "SEU_PROJECT.firebaseapp.com",
  databaseURL: "https://SEU_PROJECT.firebaseio.com",
};

const app = initializeApp(firebaseConfig);
const db = getDatabase(app);

// 📍 bairros
const bairros = [
  { nome:"Mathapue", lat:-14.55, lng:40.67 },
  { nome:"Ontupaia", lat:-14.53, lng:40.66 },
  { nome:"Triângulo", lat:-14.54, lng:40.68 },
  { nome:"Cidade Alta", lat:-14.52, lng:40.69 },
];

function getColor(status){
  if(status==="tem") return "green";
  if(status==="sem") return "red";
  if(status==="irregular") return "orange";
  return "gray";
}

export default function App() {

  const [dados, setDados] = useState({});
  const [userLoc, setUserLoc] = useState(null);

  // 🔄 carregar dados realtime
  useEffect(()=>{
    bairros.forEach(b=>{
      const r = ref(db, "agua/"+b.nome);
      onValue(r, snap=>{
        setDados(prev => ({
          ...prev,
          [b.nome]: snap.val()
        }));
      });
    });
  }, []);

  // 📍 GPS
  useEffect(()=>{
    navigator.geolocation.getCurrentPosition(pos=>{
      setUserLoc([pos.coords.latitude, pos.coords.longitude]);
    });
  }, []);

  // 🧠 bairro mais próximo
  function getNearest(){
    if(!userLoc) return null;

    let min = Infinity;
    let sel = null;

    bairros.forEach(b=>{
      let d = Math.hypot(b.lat-userLoc[0], b.lng-userLoc[1]);
      if(d < min){
        min = d;
        sel = b;
      }
    });

    return sel;
  }

  // 🚨 report
  function report(status){
    let bairro = getNearest();
    if(!bairro) return alert("Ative GPS");

    const r = ref(db, "agua/"+bairro.nome);

    runTransaction(r, data=>{
      if(!data) data = { votos:0 };
      data.votos = (data.votos||0)+1;
      data.status = status;
      return data;
    });

    alert("Report enviado para "+bairro.nome);
  }

  return (
    <div style={{height:"100vh", display:"flex", flexDirection:"column"}}>

      {/* HEADER */}
      <div style={{
        padding:"12px",
        background:"#0f172a",
        color:"white",
        fontWeight:"bold",
        textAlign:"center"
      }}>
        💧 Há Água Nacala
      </div>

      {/* MAPA */}
      <div style={{flex:1}}>
        <MapContainer center={[-14.542, 40.672]} zoom={13} style={{height:"100%"}}>
          <TileLayer url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"/>

          {bairros.map(b=>{
            let info = dados[b.nome] || {};
            return (
              <CircleMarker
                key={b.nome}
                center={[b.lat, b.lng]}
                pathOptions={{color:getColor(info.status)}}
                radius={10}
              >
                <Popup>
                  <b>{b.nome}</b><br/>
                  Estado: {info.status || "?"}<br/>
                  Confirmações: {info.votos || 0}
                </Popup>
              </CircleMarker>
            );
          })}

          {userLoc && <Marker position={userLoc}><Popup>Você está aqui</Popup></Marker>}

        </MapContainer>
      </div>

      {/* CONTROLES */}
      <div style={{
        padding:"10px",
        background:"white",
        display:"flex",
        justifyContent:"space-around",
        boxShadow:"0 -2px 10px rgba(0,0,0,0.2)"
      }}>
        <button style={{background:"green", color:"white"}} onClick={()=>report("tem")}>Tem</button>
        <button style={{background:"red", color:"white"}} onClick={()=>report("sem")}>Sem</button>
        <button style={{background:"orange", color:"white"}} onClick={()=>report("irregular")}>Irregular</button>
      </div>

    </div>
  );
}
