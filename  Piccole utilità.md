// Piccole utilità  
document.getElementById('year').textContent = new Date().getFullYear();  
  
// Se vuoi aggiungere tracking o modali, espandi qui  
// Esempio: aprire immagine in modal al click  
document.querySelectorAll('.thumb').forEach(img=>{  
  img.addEventListener('click', ()=>{  
    const modal = document.createElement('div');  
    modal.style.cssText = 'position:fixed;inset:0;background:rgba(0,0,0,0.9);display:flex;align-items:center;justify-content:center;z-index:9999';  
    const big = document.createElement('img');  
    big.src = img.src; big.style.maxWidth='95%'; big.style.maxHeight='90%'; big.style.borderRadius='8px';  
    modal.appendChild(big);  
    modal.addEventListener('click', ()=> modal.remove());  
    document.body.appendChild(modal);  
  });  
});  
