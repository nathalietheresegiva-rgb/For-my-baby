/* Floating heart button */
.btn-make {
  position: fixed;
  bottom: 200px; /* from README snippet */
  right: 30px;   /* from README snippet */
  width: 64px;
  height: 64px;
  padding: 0;
  border: none;
  background: transparent;
  cursor: pointer;
  display: grid;
  place-items: center;
  z-index: 9999;
}

/* Heart shape built from a rotated square + two circles (pseudo elements) */
.heart {
  width: 38px;
  height: 38px;
  background: #e0e0e0;
  transform: rotate(-45deg);
  display: inline-block;
  position: relative;
  transition: transform 200ms ease, background 200ms ease;
  box-shadow: 0 2px 6px rgba(0,0,0,0.15);
}
.heart::before,
.heart::after {
  content: "";
  position: absolute;
  width: 38px;
  height: 38px;
  background: inherit;
  border-radius: 50%;
  top: -19px;
  left: 0;
}
.heart::after {
  left: 19px;
  top: 0;
}

/* Idle hover */
.btn-make:hover .heart {
  transform: translateY(-4px) rotate(-45deg) scale(1.05);
}

/* Liked state */
.btn-make.liked .heart {
  background: #e74c3c;
  transform: rotate(-45deg) scale(1.08);
  box-shadow: 0 6px 16px rgba(231,76,60,0.35);
}

/* Pop animation on like */
.btn-make.liked .heart {
  animation: pop 420ms cubic-bezier(.2,.9,.2,1);
}
@keyframes pop {
  0%   { transform: rotate(-45deg) scale(0.85); }
  40%  { transform: rotate(-45deg) scale(1.25); }
  70%  { transform: rotate(-45deg) scale(0.95); }
  100% { transform: rotate(-45deg) scale(1.08); }
}