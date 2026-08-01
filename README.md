import React, { useState, useEffect, useMemo, useCallback, useRef } from "react";
import {
  LayoutGrid, CalendarDays, Fingerprint, Clock3, Wallet, Landmark, BarChart3, Settings as SettingsIcon,
  Plus, X, ChevronLeft, ChevronRight, Check, Copy, Sun, Moon, Trash2, Pencil, PiggyBank,
  TrendingUp, TrendingDown, AlertTriangle, Sparkles, LogIn, LogOut, Bell, Download, Upload, Target
} from "lucide-react";
import {
  ResponsiveContainer, BarChart, Bar, LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, PieChart, Pie, Cell
} from "recharts";

/* ============================== CONSTANTS ============================== */

const DAYS_ID = ["Minggu", "Senin", "Selasa", "Rabu", "Kamis", "Jum'at", "Sabtu"];
const DAYS_SHORT = ["Min", "Sen", "Sel", "Rab", "Kam", "Jum", "Sab"];
const MONTHS_ID = ["Januari","Februari","Maret","April","Mei","Juni","Juli","Agustus","September","Oktober","November","Desember"];

const STATUS_OPTIONS = ["Kerja", "Libur", "Cuti", "Izin"];
const STATUS_COLOR = {
  Kerja: "#0F766E",
  Libur: "#94A3B8",
  Cuti: "#7C3AED",
  Izin: "#F59E0B",
};

const EXPENSE_CATEGORIES = ["Makanan", "Transportasi", "Kuliah", "Belanja", "Tagihan", "Internet", "Hiburan", "Kesehatan", "Lainnya"];
const INCOME_CATEGORIES = ["Gaji", "Lembur", "Bonus", "Freelance", "Lainnya"];

const NAV_ITEMS = [
  { key: "dashboard", label: "Dashboard", icon: LayoutGrid },
  { key: "schedule", label: "Jadwal", icon: CalendarDays },
  { key: "attendance", label: "Absensi", icon: Fingerprint },
  { key: "overtime", label: "Lembur", icon: Clock3 },
  { key: "income", label: "Income", icon: Wallet },
  { key: "finance", label: "Finance", icon: Landmark },
  { key: "reports", label: "Laporan", icon: BarChart3 },
  { key: "settings", label: "Setelan", icon: SettingsIcon },
