$00	TLG	CLK	Super Cycle and Master Clock Reset";marks start of supercycle	
$04	TLG	CLK	MTA Pulse on next $11	    
$0C	TLG	CLK	15 Hz; synchronized to GMPS BMIN Delayed   
$0E	TLG	BSTR	First Booster Beam Reset After a Pre-pulse Cycle    
$11	TLG	BSTR	Booster Reset for Null Cycle; generated at GMPS BMIN Delayed			      
$12	TLG	BSTR	Booster Reset for Beam Pre-pulse Cycle; generated at GMPS BMIN Delayed; always preceeded by $08  
$13	TLG	BSTR	Booster Reset for Fixed Target Beam Cycle; generated at GMPS BMIN Delayed	    
$14	TLG	BSTR	Booster Reset for MI/Muon Studies; generated at GMPS BMIN Delayed	    
$15	TLG	BSTR	Booster Reset for NUMI Beam Cycle; generated at GMPS BMIN Delayed	 
$16	TLG	BSTR	Booster Reset for MI Studies; generated at GMPS BMIN Delayed	 
$17	TLG	BSTR	Booster Reset for Booster Studies Cycle; generated at GMPS BMIN Delayed 
$19	TLG	BSTR	Booster Reset for NUMI Beam Cycle; generated at GMPS BMIN Delayed 
$1A	TLG	NTF	Parasitic Beam Permit; made @ positive transition of TLG output    
$1B	TLG	NTF	Parasitic Beam Inhibit; made @ negative transition of TLG output  
$1C	TLG	BSTR	Booster Reset for MI/RR Studies; generated at GMPS BMIN Delayed  
$1D	TLG	BSTR	Booster Reset for MiniBooNe Beam Cycle; generated at GMPS BMIN Delayed	
$20	TLG	MI	MI Reset for 120 GeV Short Flattop Fixed Target Beam 
$21	TLG	MI	MI Reset for 120 GeV Long Flattop Fixed Target Beam    
$23	TLG	MI	MI Reset for NUMI Beam Cycle  
$29	TLG	MI	MI Reset for MI Studies/120 GeV to Muon Cycle  
$2A	TLG	MI	MI Reset for NuMI Beam with RR Cycle 
$2B	TLG	MI	MI Reset for MI Studies  
$2D	TLG	MI	MI Reset for 8 GeV Beam to Muon/MI Studies	  
$2E	TLG	MI	MI Reset for MI Studies 
$30	TLG	SWYD	Switchyard Reset for 120 GeV; Long Spill Extracted Beam 
$32	TLG	SWYD	Switchyard Pre Pulse 
$80	TLG	MUON	Muon Reset for non 8GeV protons to Muon via MI 
$85	TLG	MUON	Muon Reset for 8 GeV protons to Muon via MI	 
$8E	TLG	MUON/MI P1 & P2 Beamline Reset	   
$90	TLG	MUON	Muon Reset #1 for 8 GeV Protons from RR to M3 Line	  
$91	TLG	MUON	Muon Reset #2 for 8 GeV Protons from RR to M3 Line    
$93	TLG	MUON	"Muon Reset #1 for 8 GeV Protons from RR to Muon Target" 
$94	TLG	MUON	"Muon Reset #2 for 8 GeV Protons from RR to Muon Target"    
$A5	TLG	NUMI	NUMI Reset for Beam	      
$AC	TLG 	CLK	MI Abort Charge Event 
$AE	TLG	NUMI	NUMI Beamline Ramp Rest 
$BE	TLG	MI	Booster beam to Recycler	  
$BF	TLG	MI	Booster Beam to Main Injector/MiniBooNE 
$DE	TLG	RR   	RR Reset for beam to MI 
$E0	TLG	RR   	RR Reset for RR Studies 
$E1	TLG	RR      RR Reset for MI Studies   
$E2	TLG	RR	RR Reset for Fixed Target	 
$E3	TLG	RR	RR Reset for NuMI	 
$E9	TLG	RR	RR Reset for Muon  
$EA	TLG	MTA 	MTA Pre-Event   
$F1	TLG 	BSTR   	Clear $0E Holdoff 