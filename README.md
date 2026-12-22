<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IVN VPN</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
}

body {
  background: #050b09;
  color: white;
  min-height: 100vh;
  padding: 20px;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 12px 0 30px;
}

.logo {
  color: #16e6a0;
  font-size: 25px;
  font-weight: bold;
  letter-spacing: 2px;
}

.status {
  background: #10271e;
  color: #19e6a1;
  padding: 8px 13px;
  border-radius: 20px;
  font-size: 12px;
}

.card {
  background: linear-gradient(145deg,#10231c,#101513);
  border: 1px solid #19392c;
  border-radius: 25px;
  padding: 25px 18px;
  margin-bottom: 20px;
}

.subtitle {
  color: #82958b;
  font-size: 13px;
  text-align: center;
}

.timer {
  font-size: 38px;
  text-align: center;
  margin: 12px 0;
  font-weight: bold;
}

.circle {
  width: 165px;
  height: 165px;
  border-radius: 50%;
  border: 2px solid #176849;
  box-shadow: 0 0 30px #0c593b55;
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 25px auto;
  background: radial-gradient(#143c2b,#07130e);
}

.connect {
  width: 115px;
  height: 115px;
  border-radius: 50%;
  border: none;
  background: #12e9a0;
  color: #003d28;
  font-size: 37px;
  cursor: pointer;
  box-shadow: 0 0 25px #12e9a055;
}

.connect.active {
  background: #ff5656;

   
