<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>IV Chemotherapy Simulation</title>
  <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <script src="https://unpkg.com/three@0.160.0/build/three.min.js"></script>
  <script src="https://unpkg.com/@react-three/fiber@8.15.14/dist/react-three-fiber.umd.js"></script>
  <script src="https://unpkg.com/@react-three/drei@9.96.1/index.umd.js"></script>
  <script src="https://unpkg.com/framer-motion@10.18.0/dist/framer-motion.js"></script>
  <script src="https://unpkg.com/lucide@0.303.0/dist/umd/lucide.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html, body, #root { width: 100%; height: 100%; overflow: hidden; }
    body { background: #0f172a; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; }
    .touch-action-none { touch-action: none; }
  </style>
</head>
<body>
  <div id="root"></div>
  
  <script type="text/babel">
    const { useState, useEffect, useRef, useMemo, Suspense } = React;
    const { Canvas, useFrame } = ReactThreeFiber;
    const { OrbitControls, Environment, ContactShadows } = Drei;
    const { motion, AnimatePresence } = window.Motion;
    const { Activity, Shield, Droplet, AlertTriangle, CheckCircle, XCircle, Zap, Move, Info } = lucide;

    const THEME = {
      primary: '#06b6d4',
      success: '#10b981',
      danger: '#ef4444',
      warning: '#f59e0b',
      bg: '#0f172a',
    };

    const STEPS = [
      { id: 1, title: 'PPE Protocol', desc: 'Don sterile gloves before entering the hood.', icon: Shield },
      { id: 2, title: 'Hood Prep', desc: 'Wipe down surfaces with 70% Isopropyl Alcohol.', icon: Zap },
      { id: 3, title: 'Drug Withdrawal', desc: 'Insert needle and withdraw correct dosage (10ml).', icon: Droplet },
      { id: 4, title: 'Injection', desc: 'Inject drug into IV bag slowly.', icon: Activity },
      { id: 5, title: 'Labeling', desc: 'Apply patient label to the final product.', icon: Info },
    ];

    // Laminar Flow Particles
    const LaminarFlow = ({ count = 500 }) => {
      const meshRef = useRef();
      const particles = useMemo(() => {
        const temp = [];
        for (let i = 0; i < count; i++) {
          temp.push({
            x: (Math.random() - 0.5) * 10,
            y: Math.random() * 20,
            z: (Math.random() - 0.5) * 10,
            speed: 0.02 + Math.random() * 0.03
          });
        }
        return temp;
      }, [count]);

      useFrame(() => {
        if (!meshRef.current) return;
        particles.forEach((p, i) => {
          p.y -= p.speed;
          if (p.y < -10) p.y = 10;
          const matrix = new THREE.Matrix4().makeTranslation(p.x, p.y, p.z);
          meshRef.current.setMatrixAt(i, matrix);
        });
        meshRef.current.instanceMatrix.needsUpdate = true;
      });

      return (
        <instancedMesh ref={meshRef} args={[null, null, count]}>
          <sphereGeometry args={[0.03, 8, 8]} />
          <meshBasicMaterial color={THEME.primary} transparent opacity={0.3} />
        </instancedMesh>
      );
    };

    // Syringe Component
    const Syringe = ({ position, fillLevel, onInteract }) => {
      const plungerY = -1.5 + (fillLevel * 2.5);
      
      return (
        <group position={position}>
          {/* Barrel */}
          <mesh position={[0, 0, 0]} castShadow>
            <cylinderGeometry args={[0.3, 0.3, 3, 32]} />
            <meshPhysicalMaterial color="#ffffff" transmission={0.6} opacity={0.4} transparent roughness={0.1} />
          </mesh>
          
          {/* Liquid */}
          <mesh position={[0, -0.25 + (fillLevel * 1.25), 0]} scale={[0.9, Math.max(fillLevel, 0.1), 0.9]}>
            <cylinderGeometry args={[0.25, 0.25, 2.5, 32]} />
            <meshStandardMaterial color="#fbbf24" transparent opacity={0.8} />
          </mesh>

          {/* Plunger */}
          <mesh position={[0, plungerY, 0]}>
            <cylinderGeometry args={[0.1, 0.1, 3, 16]} />
            <meshStandardMaterial color="#cbd5e1" />
          </mesh>

          {/* Needle */}
          <mesh position={[0, 1.6, 0]} rotation={[Math.PI, 0, 0]}>
            <cylinderGeometry args={[0.02, 0.02, 1, 8]} />
            <meshStandardMaterial color="#94a3b8" metalness={0.8} />
          </mesh>

          {/* Interaction Zone */}
          <mesh 
            position={[0, 0, 0]} 
            visible={false}
            onPointerDown={(e) => { e.stopPropagation(); onInteract('start', e); }}
            onPointerUp={(e) => { e.stopPropagation(); onInteract('end', e); }}
            onPointerMove={(e) => { e.stopPropagation(); onInteract('move', e); }}
          >
            <boxGeometry args={[1.5, 4, 1.5]} />
          </mesh>
        </group>
      );
    };

    // Vial Component
    const Vial = ({ position }) => (
      <group position={position}>
        <mesh position={[0, 0.5, 0]} castShadow>
          <cylinderGeometry args={[0.6, 0.6, 1.5, 32]} />
          <meshPhysicalMaterial color="#e2e8f0" transmission={0.9} opacity={0.3} transparent />
        </mesh>
        <mesh position={[0, 1.3, 0]}>
          <cylinderGeometry args={[0.62, 0.62, 0.3, 32]} />
          <meshStandardMaterial color="#64748b" />
        </mesh>
        <mesh position={[0, 1.45, 0]}>
          <cylinderGeometry args={[0.65, 0.65, 0.1, 32]} />
          <meshStandardMaterial color={THEME.primary} />
        </mesh>
        <mesh position={[0, 0.2, 0]}>
          <cylinderGeometry args={[0.55, 0.55, 1.2, 32]} />
          <meshStandardMaterial color="#f59e0b" transparent opacity={0.6} />
        </mesh>
      </group>
    );

    // IV Bag Component
    const IVBag = ({ position, fillLevel }) => (
      <group position={position}>
        <mesh position={[0, 0, 0]} castShadow>
          <boxGeometry args={[2, 3, 0.5]} />
          <meshPhysicalMaterial color="#ffffff" transmission={0.7} opacity={0.4} transparent />
        </mesh>
        <mesh position={[0, -0.5 + (fillLevel * 1.2), 0]} scale={[0.9, Math.max(fillLevel, 0.1), 0.8]}>
          <boxGeometry args={[1.8, 2.8, 0.4]} />
          <meshStandardMaterial color="#3b82f6" transparent opacity={0.6} />
        </mesh>
        <mesh position={[0, 1.6, 0]}>
          <cylinderGeometry args={[0.2, 0.2, 0.5, 16]} />
          <meshStandardMaterial color="#cbd5e1" />
        </mesh>
      </group>
    );

    // Contamination Particles
    const ContaminationParticles = ({ active }) => {
      if (!active) return null;
      return (
        <group>
          {[...Array(15)].map((_, i) => (
            <mesh key={i} position={[(Math.random()-0.5)*4, (Math.random()-0.5)*4, (Math.random()-0.5)*2]}>
              <sphereGeometry args={[0.05]} />
              <meshBasicMaterial color={THEME.danger} />
            </mesh>
          ))}
        </group>
      );
    };

    // Main App
    const App = () => {
      const [step, setStep] = useState(1);
      const [xp, setXp] = useState(0);
      const [level, setLevel] = useState('Novice');
      const [glovesOn, setGlovesOn] = useState(false);
      const [hoodClean, setHoodClean] = useState(false);
      const [syringeFill, setSyringeFill] = useState(0);
      const [bagFill, setBagFill] = useState(0);
      const [contamination, setContamination] = useState(0);
      const [isDragging, setIsDragging] = useState(false);
      const [notifications, setNotifications] = useState([]);
      const lastY = useRef(0);

      const addNotification = (msg, type = 'info') => {
        const id = Date.now();
        setNotifications(prev => [...prev, { id, msg, type }]);
        setTimeout(() => setNotifications(prev => prev.filter(n => n.id !== id)), 3000);
      };

      const triggerContamination = (amount, reason) => {
        setContamination(prev => Math.min(prev + amount, 100));
        addNotification(reason, 'error');
        if (navigator.vibrate) navigator.vibrate(200);
      };

      const checkStepCompletion = () => {
        if (step === 1 && glovesOn) {
          setXp(prev => prev + 100);
          addNotification('PPE Donned Correctly', 'success');
          setStep(2);
        }
        if (step === 2 && hoodClean) {
          setXp(prev => prev + 150);
          addNotification('Hood Sterilized', 'success');
          setStep(3);
        }
        if (step === 3 && syringeFill > 0.8) {
          setXp(prev => prev + 200);
          addNotification('Drug Withdrawn', 'success');
          setStep(4);
        }
        if (step === 4 && bagFill > 0.9) {
          setXp(prev => prev + 250);
          addNotification('Injection Complete', 'success');
          setStep(5);
        }
        if (step === 5) {
          setXp(prev => prev + 300);
          addNotification('Simulation Complete!', 'success');
          if (navigator.vibrate) navigator.vibrate([100, 50, 100]);
        }
      };

      const handleSyringeInteract = (action, e) => {
        if (step !== 3 && step !== 4) return;
        if (!glovesOn) {
          triggerContamination(20, 'Touching without gloves!');
          return;
        }

        if (action === 'start') {
          setIsDragging(true);
          lastY.current = e.clientY || e.touches?.[0]?.clientY || 0;
        } else if (action === 'end') {
          setIsDragging(false);
        } else if (action === 'move' && isDragging) {
          const currentY = e.clientY || e.touches?.[0]?.clientY || 0;
          const delta = (lastY.current - currentY) * 0.01;
          lastY.current = currentY;
          
          if (step === 3) {
            setSyringeFill(prev => Math.min(Math.max(prev + delta, 0), 1));
          } else if (step === 4) {
            const newSyringe = Math.max(syringeFill - delta, 0);
            setSyringeFill(newSyringe);
            setBagFill(prev => Math.min(prev + (syringeFill - newSyringe), 1));
          }
        }
      };

      const handleCleanHood = () => {
        if (!glovesOn) {
          triggerContamination(10, 'Gloves required!');
          return;
        }
        let progress = 0;
        const interval = setInterval(() => {
          progress += 5;
          if (progress >= 100) {
            clearInterval(interval);
            setHoodClean(true);
            checkStepCompletion();
          }
        }, 50);
      };

      useEffect(() => {
        if (xp > 500) setLevel('Advanced Practitioner');
        if (xp > 1000) setLevel('Oncology Expert');
      }, [xp]);

      const currentStep = STEPS.find(s => s.id === step);
      const Icon = currentStep?.icon;

      return (
        <div className="relative w-full h-screen overflow-hidden bg-slate-900 text-white touch-action-none">
          {/* Background */}
          <div 
            className="absolute inset-0 z-0 opacity-40 bg-cover bg-center"
            style={{ backgroundImage: "url('https://images.unsplash.com/photo-1579684385127-1ef15d508118?w=1920')" }}
          />
          
          {/* 3D Scene */}
          <div className="absolute inset-0 z-0">
            <Canvas shadows camera={{ position: [0, 2, 6], fov: 50 }}>
              <color attach="background" args={['#0f172a']} />
              <ambientLight intensity={0.5} />
              <spotLight position={[5, 10, 5]} angle={0.5} penumbra={1} intensity={2} castShadow />
              <Environment preset="city" />
              
              <group position={[0, -1, 0]}>
                <LaminarFlow />
                <ContaminationParticles active={contamination > 20} />
                <Vial position={[-2, 0, 0]} />
                <IVBag position={[2, 0, 0]} fillLevel={bagFill} />
                <Syringe position={[0, 0, 1]} fillLevel={syringeFill} onInteract={handleSyringeInteract} />
                <ContactShadows resolution={1024} scale={10} blur={2} opacity={0.5} />
              </group>
              
              <OrbitControls enableZoom={false} enablePan={false} minPolarAngle={Math.PI/3} maxPolarAngle={Math.PI/2} />
            </Canvas>
          </div>

          {/* UI Overlay */}
          <div className="absolute inset-0 z-10 pointer-events-none flex flex-col justify-between p-4">
            {/* Top Stats */}
            <div className="flex justify-between items-start pointer-events-auto">
              <div className="flex flex-col gap-2">
                <div className="bg-slate-800/90 backdrop-blur p-3 rounded-xl flex items-center gap-3">
                  <div className="bg-cyan-500/20 p-2 rounded-lg text-cyan-400">
                    <Activity size={20} />
                  </div>
                  <div>
                    <div className="text-xs text-slate-400">LEVEL</div>
                    <div className="font-bold">{level}</div>
                  </div>
                </div>
                <div className="bg-slate-800/90 backdrop-blur p-3 rounded-xl flex items-center gap-3">
                  <div className="bg-amber-500/20 p-2 rounded-lg text-amber-400">
                    <Zap size={20} />
                  </div>
                  <div>
                    <div className="text-xs text-slate-400">XP</div>
                    <div className="font-bold">{xp}</div>
                  </div>
                </div>
              </div>

              {/* Sterility Meter */}
              <div className="w-28 bg-slate-800/90 backdrop-blur p-3 rounded-xl">
                <div className="flex justify-between text-xs mb-1">
                  <span className="text-slate-400">STERILE</span>
                  <span className={contamination > 20 ? 'text-red-400' : 'text-emerald-400'}>
                    {100 - contamination}%
                  </span>
                </div>
                <div className="h-2 bg-slate-700 rounded-full overflow-hidden">
                  <div 
                    className={`h-full ${contamination > 50 ? 'bg-red-500' : 'bg-emerald-500'}`}
                    style={{ width: `${100 - contamination}%` }}
                  />
                </div>
              </div>
            </div>

            {/* Step Indicator */}
            <div className="absolute top-1/4 left-0 right-0 flex justify-center">
              <div className="bg-slate-900/90 backdrop-blur-xl border border-slate-700 px-6 py-4 rounded-2xl text-center max-w-md mx-4">
                <div className="flex items-center justify-center gap-2 mb-2">
                  {Icon && <Icon className="text-cyan-400" size={24} />}
                  <h2 className="text-lg font-bold">{currentStep?.title}</h2>
                </div>
                <p className="text-slate-300 text-sm">{currentStep?.desc}</p>
                {(step === 3 || step === 4) && (
                  <div className="mt-3 h-1 w-full bg-slate-700 rounded-full overflow-hidden">
                    <div 
                      className="h-full bg-cyan-500"
                      style={{ width: `${step === 3 ? syringeFill * 100 : bagFill * 100}%` }}
                    />
                  </div>
                )}
              </div>
            </div>

            {/* Notifications */}
            <div className="absolute bottom-40 left-0 right-0 flex flex-col items-center gap-2 pointer-events-none">
              <AnimatePresence>
                {notifications.map(n => (
                  <motion.div
                    key={n.id}
                    initial={{ opacity: 0, y: 20 }}
                    animate={{ opacity: 1, y: 0 }}
                    exit={{ opacity: 0, y: -20 }}
                    className={`px-4 py-2 rounded-lg flex items-center gap-2 text-sm font-bold ${
                      n.type === 'error' ? 'bg-red-500' : n.type === 'success' ? 'bg-emerald-500' : 'bg-slate-700'
                    }`}
                  >
                    {n.type === 'error' && <XCircle size={16} />}
                    {n.type === 'success' && <CheckCircle size={16} />}
                    {n.msg}
                  </motion.div>
                ))}
              </AnimatePresence>
            </div>

            {/* Action Buttons */}
            <div className="flex flex-col gap-3 pointer-events-auto">
              {step === 1 && (
                <button
                  onClick={() => { setGlovesOn(true); checkStepCompletion(); }}
                  className="bg-cyan-600 hover:bg-cyan-500 text-white p-4 rounded-xl font-bold text-lg flex items-center justify-center gap-2"
                >
                  <Shield size={24} /> DON GLOVES
                </button>
              )}
              {step === 2 && (
                <button
                  onClick={handleCleanHood}
                  disabled={hoodClean}
                  className={`p-4 rounded-xl font-bold text-lg flex items-center justify-center gap-2 ${
                    hoodClean ? 'bg-emerald-600' : 'bg-amber-600 hover:bg-amber-500'
                  }`}
                >
                  <Zap size={24} /> {hoodClean ? 'HOOD STERILE' : 'WIPE SURFACES'}
                </button>
              )}
              {(step === 3 || step === 4) && (
                <div className="bg-slate-800/80 border border-slate-600 p-3 rounded-xl text-center text-slate-300">
                  <Move size={20} className="inline mr-2 animate-pulse" />
                  {step === 3 ? 'DRAG UP TO WITHDRAW' : 'DRAG DOWN TO INJECT'}
                </div>
              )}
              {step === 5 && (
                <button
                  onClick={checkStepCompletion}
                  className="bg-cyan-600 hover:bg-cyan-500 text-white p-4 rounded-xl font-bold text-lg flex items-center justify-center gap-2"
                >
                  <Info size={24} /> APPLY LABEL & FINISH
                </button>
              )}
            </div>
          </div>
        </div>
      );
    };

    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<App />);
  </script>
</body>
</html>


