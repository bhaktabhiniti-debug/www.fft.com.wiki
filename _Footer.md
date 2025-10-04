<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>www.fft</title>
  <style>
    body { font-family: Arial, sans-serif; margin:0; display:flex; }
    .sidebar { width:250px; background:#fff; border-right:1px solid #ddd; height:100vh; }
    .header { display:flex; justify-content:space-between; align-items:center; padding:10px; border-bottom:1px solid #ddd; }
    .menu { cursor:pointer; padding:5px; }
    .menu-options { display:none; position:absolute; background:#fff; border:1px solid #ddd; }
    .menu-options button { display:block; width:100%; padding:8px; border:none; text-align:left; background:#fff; cursor:pointer; }
    .main { flex:1; padding:20px; background:#f7f7f7; }
    .card { background:#fff; padding:15px; margin-bottom:20px; border-radius:6px; box-shadow:0 0 5px rgba(0,0,0,0.1); }
    .transactions, .members { margin-top:10px; }
    .transactions div, .members div { padding:8px; border-bottom:1px solid #eee; }
    .hidden { display:none; }
    .form input, .form textarea { width:100%; margin-bottom:10px; padding:8px; }
    .btn { padding:8px 12px; margin-top:5px; cursor:pointer; border:none; border-radius:4px; }
    .btn-primary { background:#007bff; color:#fff; }
    .btn-danger { background:#dc3545; color:#fff; }
    .btn-success { background:#28a745; color:#fff; }
  </style>
</head>
<body>
  <div class="sidebar">
    <div class="header">
      <strong>Balanced</strong>
      <div class="menu">⋮</div>
      <div class="menu-options" id="menuOptions">
        <button onclick="openForm()">Apply Loan / Deposit</button>
      </div>
    </div>
  </div>  <div class="main">
    <h1>FFT Dashboard</h1><div class="card">
  <h3>Deposit Form</h3>
  <div id="depositForm" class="hidden form">
    <input type="text" id="name" placeholder="Depositor name" />
    <input type="number" id="amount" placeholder="Amount (₹)" />
    <textarea id="note" placeholder="Note"></textarea>
    <input type="file" id="screenshot" />
    <p id="feeInfo"></p>
    <button class="btn btn-primary" onclick="submitDeposit()">Submit</button>
  </div>
</div>

<div class="card">
  <h3>Transactions</h3>
  <div class="transactions" id="transactions"></div>
</div>

<div class="card">
  <h3>Group Management</h3>
  <div class="members" id="members"></div>
</div>

  </div><script>
  const menu = document.querySelector('.menu');
  const menuOptions = document.getElementById('menuOptions');
  const depositForm = document.getElementById('depositForm');
  const transactionsDiv = document.getElementById('transactions');
  const membersDiv = document.getElementById('members');
  const feeInfo = document.getElementById('feeInfo');

  let transactions = [];
  let members = [
    { id:1, name:"Rahul Kumar", status:"pending"},
    { id:2, name:"Sima Sharma", status:"pending"}
  ];

  menu.addEventListener('click', () => {
    menuOptions.style.display = menuOptions.style.display==='block' ? 'none' : 'block';
  });

  function openForm(){
    depositForm.classList.toggle('hidden');
  }

  function calcFee(amount){
    return (amount*0.02 + 5).toFixed(2);
  }

  function submitDeposit(){
    const name = document.getElementById('name').value;
    const amount = parseFloat(document.getElementById('amount').value);
    const note = document.getElementById('note').value;
    const file = document.getElementById('screenshot').files[0];
    const fee = calcFee(amount);

    if(!name || !amount){
      alert('Name and Amount required!');
      return;
    }

    const tx = {
      id: Date.now(),
      name, amount, note, fee, date: new Date().toLocaleString(),
      screenshot: file ? file.name : null
    };
    transactions.unshift(tx);
    renderTransactions();

    document.getElementById('name').value='';
    document.getElementById('amount').value='';
    document.getElementById('note').value='';
    document.getElementById('screenshot').value=null;
    depositForm.classList.add('hidden');
  }

  function renderTransactions(){
    transactionsDiv.innerHTML = '';
    transactions.forEach(tx => {
      transactionsDiv.innerHTML += `<div>
        <strong>${tx.name}</strong> deposited ₹${tx.amount} <br>
        Fee: ₹${tx.fee} | Date: ${tx.date} <br>
        Note: ${tx.note || '-'} <br>
        ${tx.screenshot ? 'Screenshot: '+tx.screenshot : ''}
      </div>`;
    });
  }

  function renderMembers(){
    membersDiv.innerHTML = '';
    members.forEach(m => {
      let buttons = '';
      if(m.status==='pending'){
        buttons = `<button class='btn btn-success' onclick='admit(${m.id})'>Admit</button>
                   <button class='btn btn-danger' onclick='reject(${m.id})'>Reject</button>`;
      } else {
        buttons = `<span>${m.status}</span>`;
      }
      membersDiv.innerHTML += `<div><strong>${m.name}</strong> - ${buttons}</div>`;
    });
  }

  function admit(id){
    members = members.map(m => m.id===id ? {...m,status:'member'}:m);
    renderMembers();
  }

  function reject(id){
    members = members.map(m => m.id===id ? {...m,status:'rejected'}:m);
    renderMembers();
  }

  renderMembers();
</script></body>
</html>