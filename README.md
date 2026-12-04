[index.html](https://github.com/user-attachments/files/35846471/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>린두서울 직원 근태 시스템 | RINDU SEOUL</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Noto Serif KR & Pretendard -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600&family=Noto+Serif+KR:wght@500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Pretendard"', '-apple-system', 'BlinkMacSystemFont', 'system-ui', 'sans-serif'],
                        serif: ['"Noto Serif KR"', '"Cormorant Garamond"', 'serif'],
                        display: ['"Cormorant Garamond"', '"Noto Serif KR"', 'serif'],
                    },
                    colors: {
                        obsidian: {
                            800: '#232730',
                            900: '#16181D',
                            950: '#0E1014',
                        },
                        champagne: {
                            300: '#E5CE94',
                            400: '#D4B46A',
                            500: '#C5A059',
                            600: '#A6823E',
                            100: '#F8F2E4',
                            50: '#FCF9F2',
                        },
                        cream: {
                            50: '#FDFCFA',
                            100: '#FAF8F5',
                            200: '#EFECE6',
                            300: '#E2DDD3',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #FAF8F5;
            color: #16181D;
            font-family: 'Pretendard', sans-serif;
            -webkit-tap-highlight-color: transparent;
            letter-spacing: -0.015em;
        }
        .luxury-card {
            background: #FFFFFF;
            border: 1px solid #E8E3D9;
            box-shadow: 0 10px 30px -10px rgba(22, 24, 29, 0.06);
        }
        .luxury-card-elevated {
            background: #FFFFFF;
            border: 1px solid rgba(197, 160, 89, 0.35);
            box-shadow: 0 20px 40px -15px rgba(22, 24, 29, 0.1);
        }
        .obsidian-surface {
            background: linear-gradient(145deg, #1E2128 0%, #121418 100%);
        }
        .champagne-surface {
            background: linear-gradient(135deg, #CFA960 0%, #B08B43 100%);
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 5px;
            height: 5px;
        }
        ::-webkit-scrollbar-track {
            background: #FAF8F5;
        }
        ::-webkit-scrollbar-thumb {
            background: #D1CBC0;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #A6823E;
        }
        @keyframes fadeSlideUp {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-enter {
            animation: fadeSlideUp 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-champagne-500 selection:text-white">

    <!-- Global Toast Notification -->
    <div id="toast-container" class="fixed top-5 right-5 z-50 flex flex-col gap-2.5 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

    <!-- Custom Modal Container -->
    <div id="modal-backdrop" class="fixed inset-0 bg-obsidian-950/70 backdrop-blur-sm z-40 hidden flex items-center justify-center p-4 transition-opacity">
        <div id="modal-content" class="bg-white rounded-2xl shadow-2xl border border-champagne-500/30 w-full max-w-lg max-h-[90vh] overflow-y-auto animate-enter">
            <!-- Dynamic modal content injected here -->
        </div>
    </div>

    <!-- Main App Root -->
    <div id="app" class="flex-grow flex flex-col"></div>

    <!-- Footer -->
    <footer class="bg-obsidian-950 text-stone-400 py-5 px-6 border-t border-obsidian-800 text-xs">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-3">
            <div class="flex items-center gap-2.5">
                <span class="font-display text-champagne-400 font-bold tracking-[0.2em] text-sm">RINDU SEOUL</span>
                <span class="text-stone-600">|</span>
                <span class="text-stone-300">린두서울 직원 근태 시스템 (유동 근무제 운영)</span>
            </div>
            <div class="flex items-center gap-4">
                <span class="text-stone-400">기준일: 2026년 12월 4일</span>
                <button onclick="resetDemoData()" class="text-stone-400 hover:text-champagne-400 underline underline-offset-4 transition cursor-pointer">
                    데모 데이터 초기화
                </button>
            </div>
        </div>
    </footer>

    <script>
        /**
         * 린두서울 직원 근태 시스템 (RINDU SEOUL Staff Attendance System)
         * - 유동 근무제 반영: 고정 근무시간 제거, 근무/휴무 배정 및 실제 출·퇴근 클릭 시각 기록
         * - 관리자 기능: 월간 캘린더, 직원별 월 근태표 조회 및 엑셀(.csv) 다운로드, 근태 수정/휴무 승인, 계정 관리
         * - 기준 날짜: 2026년 12월 4일 (금요일)
         */
        const STORAGE_KEY = 'rindu_seoul_attendance_v2';
        const TODAY_STR = '2026-12-04';

        // 초기 데이터 생성
        function getInitialState() {
            const users = [
                { id: 'u_taehoon', name: '태훈', password: '123456', role: 'admin', department: '총괄관리', failedAttempts: 0, locked: false, resetRequested: false },
                { id: 'u_jaejeong', name: '재정', password: '123456', role: 'admin', department: '운영관리', failedAttempts: 0, locked: false, resetRequested: false },
                { id: 'u_minsu', name: '김민수', password: '111111', role: 'staff', department: '홀근무', failedAttempts: 0, locked: false, resetRequested: false },
                { id: 'u_jihye', name: '박지혜', password: '222222', role: 'staff', department: '주방근무', failedAttempts: 0, locked: false, resetRequested: false },
                { id: 'u_junho', name: '이준호', password: '333333', role: 'staff', department: '홀근무', failedAttempts: 0, locked: false, resetRequested: false },
                { id: 'u_yujin', name: '최유진', password: '444444', role: 'staff', department: '주방근무', failedAttempts: 0, locked: false, resetRequested: false }
            ];

            const schedules = {};
            const staffList = users.filter(u => u.role === 'staff');

            // 2026년 12월 유동 스케줄 및 실출퇴근 기록 생성
            for (let day = 1; day <= 31; day++) {
                const dateStr = `2026-12-${String(day).padStart(2, '0')}`;
                schedules[dateStr] = {};

                staffList.forEach((staff, idx) => {
                    const isOff = (day + idx * 2) % 6 === 0;
                    const status = isOff ? '휴무' : '근무';
                    let clockIn = '';
                    let clockOut = '';
                    let note = '';

                    if (status === '근무') {
                        if (day < 4) {
                            const sampleIn = ['10:12', '11:05', '10:30', '11:45'][idx % 4];
                            const sampleOut = ['21:30', '22:15', '21:50', '22:30'][idx % 4];
                            clockIn = sampleIn;
                            clockOut = sampleOut;
                            note = '';

                            // 12월 2일 김민수 출근 버튼 누락 케이스 샘플
                            if (day === 2 && staff.id === 'u_minsu') {
                                clockIn = '';
                                clockOut = '21:48';
                                note = '출근미등록';
                            }
                        } else if (day === 4) {
                            // 금일(12/4) 출근 완료 직원 샘플
                            if (staff.id === 'u_minsu') {
                                clockIn = '10:24';
                                note = '';
                            } else if (staff.id === 'u_jihye') {
                                clockIn = '10:08';
                                note = '';
                            }
                        }
                    }

                    schedules[dateStr][staff.id] = {
                        status, // '근무' | '휴무'
                        clockIn,
                        clockOut,
                        note
                    };
                });
            }

            // 2027년 1월 기본 스케줄 틀
            for (let day = 1; day <= 31; day++) {
                const dateStr = `2027-01-${String(day).padStart(2, '0')}`;
                schedules[dateStr] = {};
                staffList.forEach((staff) => {
                    schedules[dateStr][staff.id] = {
                        status: '근무',
                        clockIn: '',
                        clockOut: '',
                        note: ''
                    };
                });
            }

            // 초기 출퇴근 누락 수정 요청 샘플
            const attendanceRequests = [
                {
                    id: 'req_att_1',
                    userId: 'u_minsu',
                    userName: '김민수',
                    department: '홀근무',
                    date: '2026-12-02',
                    clockIn: '10:35',
                    clockOut: '21:48',
                    reason: '오픈 세팅 중 출근 버튼을 누르지 못했습니다.',
                    status: 'pending',
                    createdAt: '2026-12-03 11:10'
                }
            ];

            // 초기 다음달(2027년 1월) 휴무 신청 샘플
            const leaveRequests = [
                {
                    id: 'req_lv_1',
                    userId: 'u_jihye',
                    userName: '박지혜',
                    department: '주방근무',
                    date: '2027-01-14',
                    reason: '개인 일정으로 인한 정기 휴무 신청드립니다.',
                    status: 'pending',
                    createdAt: '2026-12-04 10:15'
                }
            ];

            return {
                users,
                schedules,
                attendanceRequests,
                leaveRequests,
                currentUser: null,
                adminTab: 'calendar', // 'calendar' | 'attendance' | 'approvals' | 'staff'
                selectedStaffForView: 'u_minsu',
                adminAttYear: 2026,
                adminAttMonth: 12,
                employeeTab: 'status', // 'status' | 'leave' | 'password'
                calendarYear: 2026,
                calendarMonth: 12,
                empViewYear: 2026,
                empViewMonth: 12
            };
        }

        let state = null;
        state = loadState();

        function loadState() {
            const initial = getInitialState();
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    const parsed = JSON.parse(saved);
                    return {
                        ...initial,
                        ...parsed,
                        attendanceRequests: Array.isArray(parsed.attendanceRequests) ? parsed.attendanceRequests : initial.attendanceRequests,
                        leaveRequests: Array.isArray(parsed.leaveRequests) ? parsed.leaveRequests : initial.leaveRequests
                    };
                }
            } catch (e) {
                console.error('State load error:', e);
            }
            saveState(initial);
            return initial;
        }

        function saveState(newState = state) {
            state = newState;
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                console.error('State save error:', e);
            }
        }

        function resetDemoData() {
            localStorage.removeItem(STORAGE_KEY);
            state = getInitialState();
            saveState(state);
            showToast('린두서울 초기 데모 데이터로 복원되었습니다.', 'info');
            render();
        }

        // 고급 토스트 알림 (alert 대체)
        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            
            const styles = {
                success: 'bg-obsidian-900 text-white border-l-4 border-champagne-500',
                error: 'bg-rose-950 text-white border-l-4 border-rose-500',
                warning: 'bg-amber-950 text-white border-l-4 border-amber-400',
                info: 'bg-stone-900 text-white border-l-4 border-champagne-300'
            };

            const icons = {
                success: 'check-circle-2',
                error: 'alert-circle',
                warning: 'alert-triangle',
                info: 'sparkles'
            };

            toast.className = `${styles[type] || styles.success} px-4 py-3.5 rounded-xl shadow-2xl flex items-center gap-3 pointer-events-auto animate-enter text-sm font-medium border border-white/10`;
            toast.innerHTML = `
                <i data-lucide="${icons[type] || 'info'}" class="w-5 h-5 shrink-0 text-champagne-400"></i>
                <span class="leading-snug">${message}</span>
            `;
            container.appendChild(toast);
            lucide.createIcons();

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateX(20px)';
                toast.style.transition = 'all 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        // 모달 유틸리티
        function openModal(htmlContent) {
            const backdrop = document.getElementById('modal-backdrop');
            const content = document.getElementById('modal-content');
            content.innerHTML = htmlContent;
            backdrop.classList.remove('hidden');
            lucide.createIcons();
        }

        function closeModal() {
            document.getElementById('modal-backdrop').classList.add('hidden');
        }

        document.getElementById('modal-backdrop').addEventListener('click', (e) => {
            if (e.target.id === 'modal-backdrop') closeModal();
        });

        function getCurrentTimeHHMM() {
            const now = new Date();
            return `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
        }

        // ==========================================
        // 1. 로그인 및 5회 오류 잠금 보안 로직
        // ==========================================
        let lockedUserForReset = null;

        function handleLogin(e) {
            e.preventDefault();
            const nameInput = document.getElementById('login-name').value.trim();
            const pwInput = document.getElementById('login-password').value.trim();

            if (!nameInput || !pwInput) {
                showToast('이름과 비밀번호 6자리를 모두 입력해주세요.', 'warning');
                return;
            }

            const user = state.users.find(u => u.name === nameInput);
            if (!user) {
                showToast('등록되지 않은 사용자 이름입니다.', 'error');
                return;
            }

            if (user.locked) {
                lockedUserForReset = user;
                showToast('비밀번호 5회 오류로 잠긴 계정입니다. 관리자에게 초기화를 요청하세요.', 'error');
                render();
                return;
            }

            if (user.password === pwInput) {
                user.failedAttempts = 0;
                lockedUserForReset = null;
                state.currentUser = user;
                if (user.role === 'admin') {
                    state.adminTab = 'calendar';
                } else {
                    state.employeeTab = 'status';
                }
                saveState();
                showToast(`린두서울 ${user.name}님 환영합니다.`, 'success');
                render();
            } else {
                user.failedAttempts = (user.failedAttempts || 0) + 1;
                if (user.failedAttempts >= 5) {
                    user.locked = true;
                    lockedUserForReset = user;
                    saveState();
                    showToast('비밀번호 5회 이상 오류로 계정이 잠겼습니다.', 'error');
                    render();
                } else {
                    saveState();
                    showToast(`비밀번호가 일치하지 않습니다. (오류 ${user.failedAttempts}/5회)`, 'error');
                }
            }
        }

        function requestPasswordReset(userId) {
            const user = state.users.find(u => u.id === userId);
            if (!user) return;
            user.resetRequested = true;
            saveState();
            showToast(`${user.name}님의 비밀번호 초기화 요청이 관리자(태훈, 재정)에게 전송되었습니다.`, 'success');
            render();
        }

        function handleLogout() {
            state.currentUser = null;
            lockedUserForReset = null;
            saveState();
            showToast('로그아웃 되었습니다.', 'info');
            render();
        }

        // ==========================================
        // 2. 관리자 기능 (태훈, 재정 전용)
        // ==========================================
        function setAdminTab(tab) {
            state.adminTab = tab;
            saveState();
            render();
        }

        function changeCalendarMonth(delta) {
            let m = state.calendarMonth + delta;
            let y = state.calendarYear;
            if (m > 12) { m = 1; y++; }
            else if (m < 1) { m = 12; y--; }
            state.calendarYear = y;
            state.calendarMonth = m;
            saveState();
            render();
        }

        // 일자 클릭 시 근무/휴무 배정 모달
        function openDayScheduleModal(dateStr) {
            const staffList = state.users.filter(u => u.role === 'staff');
            if (!state.schedules[dateStr]) state.schedules[dateStr] = {};

            const rowsHtml = staffList.map(staff => {
                const record = state.schedules[dateStr][staff.id] || {
                    status: '근무',
                    clockIn: '',
                    clockOut: '',
                    note: ''
                };
                const isWork = record.status === '근무';

                return `
                    <div class="flex items-center justify-between p-3.5 rounded-xl border ${isWork ? 'border-champagne-500/40 bg-champagne-50/60' : 'border-cream-300 bg-cream-100/70'}">
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="font-bold text-obsidian-900">${staff.name}</span>
                                <span class="text-xs px-2 py-0.5 rounded-full font-medium ${staff.department === '홀근무' ? 'bg-amber-100 text-amber-900' : 'bg-emerald-100 text-emerald-900'}">
                                    ${staff.department}
                                </span>
                            </div>
                            <p class="text-xs text-stone-500 mt-1">
                                ${isWork ? '유동 근무 배정 (출·퇴근 버튼으로 시간 기록)' : '지정 휴무일'}
                            </p>
                        </div>
                        <div class="flex rounded-lg overflow-hidden border border-stone-300 bg-white">
                            <button type="button" onclick="toggleStaffDayStatus('${dateStr}', '${staff.id}', '근무')"
                                class="px-3.5 py-2 text-xs font-bold transition cursor-pointer ${isWork ? 'bg-obsidian-900 text-champagne-400' : 'text-stone-600 hover:bg-stone-100'}">
                                근무
                            </button>
                            <button type="button" onclick="toggleStaffDayStatus('${dateStr}', '${staff.id}', '휴무')"
                                class="px-3.5 py-2 text-xs font-bold transition cursor-pointer ${!isWork ? 'bg-rose-600 text-white' : 'text-stone-600 hover:bg-stone-100'}">
                                휴무
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            openModal(`
                <div class="p-6">
                    <div class="flex items-center justify-between border-b border-cream-200 pb-4 mb-4">
                        <div>
                            <span class="font-display text-xs font-bold text-champagne-600 uppercase tracking-widest">SHIFT ROSTER</span>
                            <h3 class="text-xl font-serif font-bold text-obsidian-900">${dateStr} 근무 및 휴무 배정</h3>
                        </div>
                        <button onclick="closeModal()" class="p-2 text-stone-400 hover:text-obsidian-900 rounded-lg cursor-pointer">
                            <i data-lucide="x" class="w-5 h-5"></i>
                        </button>
                    </div>
                    <p class="text-xs text-stone-500 mb-4 leading-relaxed">
                        린두서울은 유동 근무제로 운영됩니다. 일자별로 각 직원의 <strong>근무</strong> 또는 <strong>휴무</strong> 여부를 배정하세요.
                    </p>
                    <div class="space-y-2.5 max-h-80 overflow-y-auto pr-1">
                        ${rowsHtml}
                    </div>
                    <div class="mt-6 flex justify-end">
                        <button onclick="closeModal()" class="px-5 py-2.5 bg-obsidian-900 text-champagne-400 text-sm font-bold rounded-xl hover:bg-obsidian-800 transition cursor-pointer">
                            배정 완료
                        </button>
                    </div>
                </div>
            `);
        }

        function toggleStaffDayStatus(dateStr, staffId, newStatus) {
            if (!state.schedules[dateStr]) state.schedules[dateStr] = {};
            const existing = state.schedules[dateStr][staffId] || { clockIn: '', clockOut: '', note: '' };

            state.schedules[dateStr][staffId] = {
                ...existing,
                status: newStatus
            };
            saveState();
            openDayScheduleModal(dateStr);
            render();
        }

        // 출퇴근 누락 수정 요청 승인 및 비고 자동 반영
        function approveAttendanceRequest(reqId) {
            const req = state.attendanceRequests.find(r => r.id === reqId);
            if (!req) return;

            const customIn = document.getElementById(`req-in-${reqId}`)?.value || req.clockIn;
            const customOut = document.getElementById(`req-out-${reqId}`)?.value || req.clockOut;
            const customNote = document.getElementById(`req-note-${reqId}`)?.value.trim() || '출근확인 미등록 수정';

            if (!state.schedules[req.date]) state.schedules[req.date] = {};
            const currentRec = state.schedules[req.date][req.userId] || { status: '근무' };

            state.schedules[req.date][req.userId] = {
                ...currentRec,
                status: '근무',
                clockIn: customIn,
                clockOut: customOut,
                note: customNote
            };

            req.status = 'approved';
            saveState();
            showToast(`${req.userName}님의 출퇴근 기록이 수정되었으며 비고란에 '${customNote}'(이)가 반영되었습니다.`, 'success');
            render();
        }

        // 관리자 직접 근태 수동 수정
        function handleManualAttendanceUpdate(e) {
            e.preventDefault();
            const userId = document.getElementById('manual-user').value;
            const dateStr = document.getElementById('manual-date').value;
            const clockIn = document.getElementById('manual-in').value;
            const clockOut = document.getElementById('manual-out').value;
            const note = document.getElementById('manual-note').value.trim() || '출근확인 미등록 수정';

            if (!userId || !dateStr) {
                showToast('직원과 날짜를 선택해주세요.', 'warning');
                return;
            }

            if (!state.schedules[dateStr]) state.schedules[dateStr] = {};
            const prev = state.schedules[dateStr][userId] || { status: '근무' };

            state.schedules[dateStr][userId] = {
                ...prev,
                status: '근무',
                clockIn,
                clockOut,
                note
            };

            saveState();
            const staff = state.users.find(u => u.id === userId);
            showToast(`${staff?.name}님의 ${dateStr} 근태 기록이 수정되었습니다.`, 'success');
            render();
        }

        // 다음달 휴무 신청 승인 / 반려
        function handleLeaveDecision(reqId, decision) {
            const req = state.leaveRequests.find(r => r.id === reqId);
            if (!req) return;

            req.status = decision;
            if (decision === 'approved') {
                if (!state.schedules[req.date]) state.schedules[req.date] = {};
                state.schedules[req.date][req.userId] = {
                    status: '휴무',
                    clockIn: '',
                    clockOut: '',
                    note: '휴무 승인'
                };
                showToast(`${req.userName}님의 ${req.date} 휴무 신청이 승인되었습니다.`, 'success');
            } else {
                showToast(`${req.userName}님의 휴무 신청이 반려되었습니다.`, 'info');
            }
            saveState();
            render();
        }

        // 신규 직원 등록 및 6자리 비밀번호 발급
        function handleAddStaff(e) {
            e.preventDefault();
            const name = document.getElementById('new-staff-name').value.trim();
            const department = document.getElementById('new-staff-dept').value;
            const password = document.getElementById('new-staff-pw').value.trim();

            if (!name) {
                showToast('직원 이름을 입력해주세요.', 'warning');
                return;
            }
            if (!/^\d{6}$/.test(password)) {
                showToast('비밀번호는 반드시 숫자 6자리로 입력해주세요.', 'warning');
                return;
            }
            if (state.users.some(u => u.name === name)) {
                showToast('이미 동일한 이름이 등록되어 있습니다.', 'error');
                return;
            }

            const newId = 'u_' + Date.now();
            state.users.push({
                id: newId,
                name,
                password,
                role: 'staff',
                department,
                failedAttempts: 0,
                locked: false,
                resetRequested: false
            });

            ['2026-12', '2027-01'].forEach(ym => {
                for (let d = 1; d <= 31; d++) {
                    const ds = `${ym}-${String(d).padStart(2, '0')}`;
                    if (!state.schedules[ds]) state.schedules[ds] = {};
                    state.schedules[ds][newId] = {
                        status: '근무',
                        clockIn: '',
                        clockOut: '',
                        note: ''
                    };
                }
            });

            saveState();
            showToast(`${name} (${department}) 계정이 생성되었습니다. 초기 비밀번호: ${password}`, 'success');
            render();
        }

        function generateRandom6Digit() {
            const rand = Math.floor(100000 + Math.random() * 900000);
            const input = document.getElementById('new-staff-pw');
            if (input) input.value = String(rand);
        }

        // 비밀번호 초기화 모달 및 실행
        function openResetPasswordModal(userId) {
            const user = state.users.find(u => u.id === userId);
            if (!user) return;
            const defaultNewPw = '123456';

            openModal(`
                <div class="p-6">
                    <div class="flex items-center justify-between border-b border-cream-200 pb-4 mb-4">
                        <h3 class="text-lg font-serif font-bold text-obsidian-900">비밀번호 초기화 및 재발급</h3>
                        <button onclick="closeModal()" class="text-stone-400 hover:text-obsidian-900 cursor-pointer"><i data-lucide="x" class="w-5 h-5"></i></button>
                    </div>
                    <p class="text-sm text-stone-600 mb-4 leading-relaxed">
                        <strong class="text-obsidian-900">${user.name} (${user.department})</strong> 직원의 계정 잠금을 해제하고 새로운 6자리 비밀번호를 발급합니다.
                    </p>
                    <div class="mb-5">
                        <label class="block text-xs font-bold text-stone-600 mb-1.5">새 비밀번호 (숫자 6자리)</label>
                        <input type="text" id="admin-reset-pw-input" maxlength="6" value="${defaultNewPw}"
                            class="w-full px-4 py-3 rounded-xl border border-stone-300 font-mono text-lg tracking-widest text-center focus:outline-none focus:border-champagne-500">
                    </div>
                    <div class="flex justify-end gap-2">
                        <button onclick="closeModal()" class="px-4 py-2.5 rounded-xl border border-stone-300 text-sm font-medium text-stone-600 hover:bg-stone-50 cursor-pointer">취소</button>
                        <button onclick="confirmAdminResetPassword('${user.id}')" class="px-5 py-2.5 rounded-xl bg-obsidian-900 text-champagne-400 text-sm font-bold hover:bg-obsidian-800 cursor-pointer">초기화 완료</button>
                    </div>
                </div>
            `);
        }

        function confirmAdminResetPassword(userId) {
            const newPw = document.getElementById('admin-reset-pw-input').value.trim();
            if (!/^\d{6}$/.test(newPw)) {
                showToast('비밀번호는 숫자 6자리로 입력해주세요.', 'warning');
                return;
            }
            const user = state.users.find(u => u.id === userId);
            if (!user) return;

            user.password = newPw;
            user.locked = false;
            user.failedAttempts = 0;
            user.resetRequested = false;
            saveState();
            closeModal();
            showToast(`${user.name}님의 비밀번호가 [${newPw}]로 초기화되었습니다.`, 'success');
            render();
        }

        function quickResetTo123456(userId) {
            const user = state.users.find(u => u.id === userId);
            if (!user) return;
            user.password = '123456';
            user.locked = false;
            user.failedAttempts = 0;
            user.resetRequested = false;
            saveState();
            showToast(`${user.name}님의 계정 잠금이 해제되고 비밀번호가 [123456]으로 초기화되었습니다.`, 'success');
            render();
        }

        // 직원 삭제 모달
        function openDeleteStaffModal(userId) {
            const user = state.users.find(u => u.id === userId);
            if (!user) return;
            openModal(`
                <div class="p-6">
                    <div class="flex items-center gap-3 text-rose-600 mb-3">
                        <i data-lucide="alert-triangle" class="w-6 h-6"></i>
                        <h3 class="text-lg font-serif font-bold text-obsidian-900">직원 계정 삭제 확인</h3>
                    </div>
                    <p class="text-sm text-stone-600 mb-6 leading-relaxed">
                        정말로 <strong>${user.name} (${user.department})</strong> 직원을 삭제하시겠습니까?<br>
                        삭제 후 해당 직원은 린두서울 근태 시스템에 로그인할 수 없습니다.
                    </p>
                    <div class="flex justify-end gap-2">
                        <button onclick="closeModal()" class="px-4 py-2.5 rounded-xl border border-stone-300 text-sm font-medium text-stone-600 hover:bg-stone-50 cursor-pointer">취소</button>
                        <button onclick="confirmDeleteStaff('${user.id}')" class="px-5 py-2.5 rounded-xl bg-rose-600 text-white text-sm font-bold hover:bg-rose-700 cursor-pointer">삭제 실행</button>
                    </div>
                </div>
            `);
        }

        function confirmDeleteStaff(userId) {
            const user = state.users.find(u => u.id === userId);
            state.users = state.users.filter(u => u.id !== userId);
            saveState();
            closeModal();
            showToast(`${user?.name} 직원이 삭제되었습니다.`, 'info');
            render();
        }

        // 관리자용 직원별 월 근태 조회 필터 변경 및 엑셀(CSV) 다운로드
        function setSelectedStaffForView(staffId) {
            state.selectedStaffForView = staffId;
            saveState();
            render();
        }

        function changeAdminAttMonth(delta) {
            let m = state.adminAttMonth + delta;
            let y = state.adminAttYear;
            if (m > 12) { m = 1; y++; }
            else if (m < 1) { m = 12; y--; }
            state.adminAttYear = y;
            state.adminAttMonth = m;
            saveState();
            render();
        }

        function downloadStaffMonthlyExcel(staffId) {
            const staff = state.users.find(u => u.id === staffId);
            if (!staff) {
                showToast('직원 정보를 찾을 수 없습니다.', 'error');
                return;
            }

            const y = state.adminAttYear;
            const m = state.adminAttMonth;
            const daysInMonth = new Date(y, m, 0).getDate();

            // 엑셀 한글 깨짐 방지를 위한 UTF-8 BOM 추가
            let csvRows = [
                [`린두서울(RINDU SEOUL) 직원 월간 근태 기록부`],
                [`대상 직원: ${staff.name}`, `근무 파트: ${staff.department}`, `조회 연월: ${y}년 ${m}월`],
                [],
                ['일자', '요일', '근무구분', '출근시간', '퇴근시간', '비고']
            ];

            const dayNames = ['일', '월', '화', '수', '목', '금', '토'];

            for (let d = 1; d <= daysInMonth; d++) {
                const dateObj = new Date(y, m - 1, d);
                const dayOfWeek = dayNames[dateObj.getDay()];
                const dateStr = `${y}-${String(m).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
                const rec = state.schedules[dateStr]?.[staff.id] || {
                    status: '근무',
                    clockIn: '',
                    clockOut: '',
                    note: ''
                };

                const isWork = rec.status === '근무';
                const clockInVal = isWork ? (rec.clockIn || '') : '';
                const clockOutVal = isWork ? (rec.clockOut || '') : '';
                const noteVal = (rec.note || '').replace(/"/g, '""');

                csvRows.push([
                    `"${dateStr}"`,
                    `"${dayOfWeek}"`,
                    `"${rec.status}"`,
                    `"${clockInVal}"`,
                    `"${clockOutVal}"`,
                    `"${noteVal}"`
                ]);
            }

            const csvContent = '\uFEFF' + csvRows.map(row => row.join(',')).join('\r\n');
            const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);

            const link = document.createElement('a');
            link.href = url;
            link.setAttribute('download', `린두서울_근태기록_${staff.name}_${y}년${String(m).padStart(2, '0')}월.csv`);
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(url);

            showToast(`${staff.name} 직원의 ${y}년 ${m}월 근태 엑셀 파일이 다운로드되었습니다.`, 'success');
        }

        // ==========================================
        // 3. 직원 전용 포털 기능 로직
        // ==========================================
        function setEmployeeTab(tab) {
            state.employeeTab = tab;
            saveState();
            render();
        }

        function changeEmpViewMonth(delta) {
            let m = state.empViewMonth + delta;
            let y = state.empViewYear;
            if (m > 12) { m = 1; y++; }
            else if (m < 1) { m = 12; y--; }
            state.empViewYear = y;
            state.empViewMonth = m;
            saveState();
            render();
        }

        function handleClockIn() {
            const user = state.currentUser;
            if (!user) return;

            if (!state.schedules[TODAY_STR]) state.schedules[TODAY_STR] = {};
            const rec = state.schedules[TODAY_STR][user.id] || { status: '근무', clockIn: '', clockOut: '', note: '' };

            if (rec.status === '휴무') {
                showToast('금일은 휴무일로 지정되어 있습니다.', 'warning');
                return;
            }
            if (rec.clockIn) {
                showToast(`이미 출근 등록이 완료되었습니다. (${rec.clockIn})`, 'info');
                return;
            }

            const nowTime = getCurrentTimeHHMM();
            rec.clockIn = nowTime;
            state.schedules[TODAY_STR][user.id] = rec;
            saveState();
            showToast(`${nowTime} 출근 체크가 완료되었습니다.`, 'success');
            render();
        }

        function handleClockOut() {
            const user = state.currentUser;
            if (!user) return;

            const rec = state.schedules[TODAY_STR]?.[user.id];
            if (!rec || rec.status === '휴무') {
                showToast('금일은 휴무일입니다.', 'warning');
                return;
            }
            if (!rec.clockIn) {
                showToast('출근 기록이 없습니다. 먼저 출근 체크를 하거나 누락 수정 요청을 진행하세요.', 'warning');
                return;
            }
            if (rec.clockOut) {
                showToast(`이미 퇴근 등록이 완료되었습니다. (${rec.clockOut})`, 'info');
                return;
            }

            const nowTime = getCurrentTimeHHMM();
            rec.clockOut = nowTime;
            state.schedules[TODAY_STR][user.id] = rec;
            saveState();
            showToast(`${nowTime} 퇴근 체크가 완료되었습니다. 수고하셨습니다.`, 'success');
            render();
        }

        // 출퇴근 누락 관리자 수정 요청 모달
        function openMissedAttendanceModal() {
            const user = state.currentUser;
            if (!user) return;

            let dateOptions = '';
            for (let d = 1; d <= 31; d++) {
                const ds = `2026-12-${String(d).padStart(2, '0')}`;
                const selected = ds === '2026-12-02' ? 'selected' : '';
                dateOptions += `<option value="${ds}" ${selected}>2026년 12월 ${d}일</option>`;
            }

            openModal(`
                <form onsubmit="submitMissedAttendanceRequest(event)" class="p-6">
                    <div class="flex items-center justify-between border-b border-cream-200 pb-4 mb-4">
                        <div>
                            <span class="font-display text-xs font-bold text-champagne-600 uppercase tracking-widest">ATTENDANCE CORRECTION</span>
                            <h3 class="text-lg font-serif font-bold text-obsidian-900">출근 누락 / 시간 수정 요청</h3>
                        </div>
                        <button type="button" onclick="closeModal()" class="text-stone-400 hover:text-obsidian-900 cursor-pointer"><i data-lucide="x" class="w-5 h-5"></i></button>
                    </div>
                    <p class="text-xs text-stone-500 mb-4 leading-relaxed">
                        실수로 출근 또는 퇴근 버튼을 누르지 못한 경우 실제 근무 시간을 입력해 요청하시면, 관리자 확인 후 비고란에 <strong class="text-obsidian-900">'출근확인 미등록 수정'</strong>으로 기록됩니다.
                    </p>
                    <div class="space-y-4">
                        <div>
                            <label class="block text-xs font-bold text-stone-700 mb-1">근무 일자 선택</label>
                            <select id="miss-date" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-300 text-sm focus:outline-none focus:border-champagne-500">
                                ${dateOptions}
                            </select>
                        </div>
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-bold text-stone-700 mb-1">실제 출근 시간</label>
                                <input type="time" id="miss-in" value="10:30" required class="w-full px-3.5 py-2.5 rounded-xl border border-stone-300 text-sm focus:outline-none focus:border-champagne-500">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-stone-700 mb-1">실제 퇴근 시간</label>
                                <input type="time" id="miss-out" value="21:50" required class="w-full px-3.5 py-2.5 rounded-xl border border-stone-300 text-sm focus:outline-none focus:border-champagne-500">
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-stone-700 mb-1">요청 사유</label>
                            <textarea id="miss-reason" rows="2" required placeholder="예: 오픈 준비로 바빠 출근 버튼을 누르지 못했습니다."
                                class="w-full px-3.5 py-2.5 rounded-xl border border-stone-300 text-sm focus:outline-none focus:border-champagne-500"></textarea>
                        </div>
                    </div>
                    <div class="mt-6 flex justify-end gap-2">
                        <button type="button" onclick="closeModal()" class="px-4 py-2.5 rounded-xl border border-stone-300 text-sm font-medium text-stone-600 hover:bg-stone-50 cursor-pointer">취소</button>
                        <button type="submit" class="px-5 py-2.5 rounded-xl bg-obsidian-900 text-champagne-400 text-sm font-bold hover:bg-obsidian-800 cursor-pointer">관리자 수정 요청</button>
                    </div>
                </form>
            `);
        }

        function submitMissedAttendanceRequest(e) {
            e.preventDefault();
            const user = state.currentUser;
            const date = document.getElementById('miss-date').value;
            const clockIn = document.getElementById('miss-in').value;
            const clockOut = document.getElementById('miss-out').value;
            const reason = document.getElementById('miss-reason').value.trim();

            state.attendanceRequests.unshift({
                id: 'req_att_' + Date.now(),
                userId: user.id,
                userName: user.name,
                department: user.department,
                date,
                clockIn,
                clockOut,
                reason,
                status: 'pending',
                createdAt: `${TODAY_STR} ${getCurrentTimeHHMM()}`
            });

            saveState();
            closeModal();
            showToast('관리자에게 출퇴근 시간 수정 요청이 전송되었습니다.', 'success');
            render();
        }

        // 다음달(2027년 1월) 휴무 신청
        let selectedLeaveDate = '2027-01-10';

        function selectNextMonthDay(dateStr) {
            selectedLeaveDate = dateStr;
            render();
        }

        function submitLeaveRequest(e) {
            e.preventDefault();
            const user = state.currentUser;
            const reason = document.getElementById('leave-reason').value.trim() || '개인 정기 휴무 신청';

            if (!selectedLeaveDate) {
                showToast('휴무를 희망하는 날짜를 선택해주세요.', 'warning');
                return;
            }

            const duplicate = state.leaveRequests.find(r => r.userId === user.id && r.date === selectedLeaveDate && r.status !== 'rejected');
            if (duplicate) {
                showToast('이미 해당 날짜에 신청된 휴무 내역이 존재합니다.', 'warning');
                return;
            }

            state.leaveRequests.unshift({
                id: 'req_lv_' + Date.now(),
                userId: user.id,
                userName: user.name,
                department: user.department,
                date: selectedLeaveDate,
                reason,
                status: 'pending',
                createdAt: `${TODAY_STR} ${getCurrentTimeHHMM()}`
            });

            saveState();
            showToast(`${selectedLeaveDate} 휴무 신청서가 관리자에게 전송되었습니다.`, 'success');
            render();
        }

        // 비밀번호 변경
        function handleChangePassword(e) {
            e.preventDefault();
            const user = state.users.find(u => u.id === state.currentUser.id);
            const currentPw = document.getElementById('cur-pw').value.trim();
            const newPw = document.getElementById('new-pw').value.trim();
            const confirmPw = document.getElementById('confirm-pw').value.trim();

            if (currentPw !== user.password) {
                showToast('현재 비밀번호가 일치하지 않습니다.', 'error');
                return;
            }
            if (!/^\d{6}$/.test(newPw)) {
                showToast('새 비밀번호는 반드시 숫자 6자리여야 합니다.', 'warning');
                return;
            }
            if (newPw !== confirmPw) {
                showToast('새 비밀번호 확인이 일치하지 않습니다.', 'error');
                return;
            }

            user.password = newPw;
            state.currentUser = user;
            saveState();
            showToast('비밀번호가 안전하게 변경되었습니다.', 'success');
            document.getElementById('cur-pw').value = '';
            document.getElementById('new-pw').value = '';
            document.getElementById('confirm-pw').value = '';
        }

        // ==========================================
        // 4. UI 렌더링 컴포넌트
        // ==========================================

        // [화면 0] 로그인 및 보안 화면 (비밀번호 노출 제거)
        function renderLoginScreen() {
            return `
                <div class="flex-grow flex items-center justify-center p-4 sm:p-8 bg-gradient-to-b from-cream-100 via-cream-50 to-champagne-50">
                    <div class="w-full max-w-md animate-enter">
                        <!-- Luxury Brand Header -->
                        <div class="text-center mb-8">
                            <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl obsidian-surface text-champagne-400 shadow-xl mb-5 border border-champagne-500/40">
                                <span class="font-display text-2xl font-bold tracking-widest">RS</span>
                            </div>
                            <p class="font-display text-champagne-600 tracking-[0.3em] text-xs font-bold uppercase mb-1.5">RINDU SEOUL HOSPITALITY</p>
                            <h1 class="font-serif text-2xl sm:text-3xl font-bold text-obsidian-900 tracking-tight">린두서울 직원 근태 시스템</h1>
                            <p class="text-stone-500 text-sm mt-2">관리자 발급 이름과 6자리 비밀번호로 로그인하십시오</p>
                        </div>

                        <!-- Login Card -->
                        <div class="luxury-card-elevated rounded-3xl p-6 sm:p-9">
                            <form onsubmit="handleLogin(event)" class="space-y-5">
                                <div>
                                    <label class="block text-xs font-bold text-obsidian-800 uppercase tracking-wider mb-2">직원 / 관리자 이름</label>
                                    <div class="relative">
                                        <i data-lucide="user" class="w-4 h-4 text-stone-400 absolute left-4 top-1/2 -translate-y-1/2"></i>
                                        <input type="text" id="login-name" placeholder="성함을 입력하세요" autocomplete="off"
                                            class="w-full pl-11 pr-4 py-3.5 rounded-xl border border-cream-300 bg-cream-50 text-obsidian-900 font-medium focus:outline-none focus:border-champagne-500 focus:bg-white transition">
                                    </div>
                                </div>

                                <div>
                                    <label class="block text-xs font-bold text-obsidian-800 uppercase tracking-wider mb-2">비밀번호 (숫자 6자리)</label>
                                    <div class="relative">
                                        <i data-lucide="lock" class="w-4 h-4 text-stone-400 absolute left-4 top-1/2 -translate-y-1/2"></i>
                                        <input type="password" id="login-password" maxlength="6" inputmode="numeric" placeholder="••••••"
                                            class="w-full pl-11 pr-4 py-3.5 rounded-xl border border-cream-300 bg-cream-50 text-obsidian-900 font-mono text-lg tracking-[0.35em] focus:outline-none focus:border-champagne-500 focus:bg-white transition">
                                    </div>
                                </div>

                                <button type="submit"
                                    class="w-full py-4 rounded-xl obsidian-surface text-champagne-400 font-bold text-sm tracking-wide shadow-lg hover:opacity-95 active:scale-[0.99] transition flex items-center justify-center gap-2 border border-champagne-500/30 cursor-pointer">
                                    <span>시스템 접속하기</span>
                                    <i data-lucide="arrow-right" class="w-4 h-4"></i>
                                </button>
                            </form>

                            <!-- 5회 오류 잠금 시 관리자 초기화 요청 배너 -->
                            ${lockedUserForReset ? `
                                <div class="mt-5 p-4 rounded-2xl bg-rose-50 border border-rose-200 animate-enter">
                                    <div class="flex items-start gap-2.5">
                                        <i data-lucide="shield-alert" class="w-5 h-5 text-rose-600 shrink-0 mt-0.5"></i>
                                        <div class="flex-1">
                                            <p class="text-xs font-bold text-rose-900">
                                                [${lockedUserForReset.name}] 계정이 비밀번호 5회 오류로 잠겼습니다.
                                            </p>
                                            <p class="text-xs text-rose-700 mt-1 leading-relaxed">
                                                관리자(태훈, 재정)에게 비밀번호 초기화를 요청하시면 즉시 잠금이 해제됩니다.
                                            </p>
                                            ${lockedUserForReset.resetRequested ? `
                                                <div class="mt-3 px-3 py-2 rounded-lg bg-rose-100 text-rose-900 text-xs font-bold text-center">
                                                    ✓ 관리자 초기화 요청이 전송되었습니다.
                                                </div>
                                            ` : `
                                                <button type="button" onclick="requestPasswordReset('${lockedUserForReset.id}')"
                                                    class="mt-3 w-full py-2.5 px-4 rounded-xl bg-rose-600 text-white text-xs font-bold hover:bg-rose-700 transition cursor-pointer shadow-sm">
                                                    관리자 비밀번호 초기화 요청
                                                </button>
                                            `}
                                        </div>
                                    </div>
                                </div>
                            ` : ''}
                        </div>
                    </div>
                </div>
            `;
        }

        // [화면 1] 관리자 통합 대시보드 (태훈, 재정 전용)
        function renderAdminDashboard() {
            const user = state.currentUser;
            const staffList = state.users.filter(u => u.role === 'staff');

            const pendingAttCount = state.attendanceRequests.filter(r => r.status === 'pending').length;
            const pendingLeaveCount = state.leaveRequests.filter(r => r.status === 'pending').length;
            const resetReqCount = staffList.filter(u => u.locked || u.resetRequested).length;
            const totalApprovalBadge = pendingAttCount + pendingLeaveCount + resetReqCount;

            const todaySched = state.schedules[TODAY_STR] || {};
            const todayHallStaff = staffList.filter(s => s.department === '홀근무' && todaySched[s.id]?.status === '근무');
            const todayKitchenStaff = staffList.filter(s => s.department === '주방근무' && todaySched[s.id]?.status === '근무');

            return `
                <!-- Luxury Obsidian Top Bar -->
                <header class="obsidian-surface text-white shadow-xl sticky top-0 z-30 border-b border-champagne-500/25">
                    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-4 flex flex-col md:flex-row md:items-center md:justify-between gap-4">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-3.5">
                                <div class="w-10 h-10 rounded-xl bg-champagne-500/15 border border-champagne-500/40 flex items-center justify-center text-champagne-400">
                                    <span class="font-display font-bold text-base tracking-wider">RS</span>
                                </div>
                                <div>
                                    <div class="flex items-center gap-2">
                                        <h1 class="font-serif text-lg sm:text-xl font-bold tracking-tight text-white">린두서울 직원 근태 시스템</h1>
                                        <span class="text-[10px] px-2 py-0.5 rounded-full bg-champagne-500/20 text-champagne-300 font-bold tracking-widest border border-champagne-500/30">ADMIN</span>
                                    </div>
                                    <p class="text-xs text-stone-400">관리자 <strong class="text-champagne-300">${user.name}</strong>님 · 유동 근무 통합 관리</p>
                                </div>
                            </div>
                            <button onclick="handleLogout()" class="md:hidden px-3 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-xs font-medium flex items-center gap-1.5 cursor-pointer">
                                <i data-lucide="log-out" class="w-4 h-4"></i> 로그아웃
                            </button>
                        </div>

                        <!-- Admin Navigation Tabs -->
                        <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto pb-1 md:pb-0">
                            <button onclick="setAdminTab('calendar')"
                                class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap flex items-center gap-2 cursor-pointer ${state.adminTab === 'calendar' ? 'champagne-surface text-obsidian-950 shadow-md' : 'text-stone-300 hover:bg-white/10'}">
                                <i data-lucide="calendar-days" class="w-4 h-4"></i>
                                <span>월간 근무 캘린더</span>
                            </button>
                            <button onclick="setAdminTab('attendance')"
                                class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap flex items-center gap-2 cursor-pointer ${state.adminTab === 'attendance' ? 'champagne-surface text-obsidian-950 shadow-md' : 'text-stone-300 hover:bg-white/10'}">
                                <i data-lucide="file-spreadsheet" class="w-4 h-4"></i>
                                <span>직원별 월 근태표</span>
                            </button>
                            <button onclick="setAdminTab('approvals')"
                                class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap flex items-center gap-2 cursor-pointer ${state.adminTab === 'approvals' ? 'champagne-surface text-obsidian-950 shadow-md' : 'text-stone-300 hover:bg-white/10'}">
                                <i data-lucide="clipboard-check" class="w-4 h-4"></i>
                                <span>근태 수정 및 승인함</span>
                                ${totalApprovalBadge > 0 ? `<span class="px-1.5 py-0.5 text-[11px] rounded-full ${state.adminTab === 'approvals' ? 'bg-obsidian-950 text-champagne-400' : 'bg-rose-500 text-white'} font-bold">${totalApprovalBadge}</span>` : ''}
                            </button>
                            <button onclick="setAdminTab('staff')"
                                class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap flex items-center gap-2 cursor-pointer ${state.adminTab === 'staff' ? 'champagne-surface text-obsidian-950 shadow-md' : 'text-stone-300 hover:bg-white/10'}">
                                <i data-lucide="users" class="w-4 h-4"></i>
                                <span>직원 및 계정 관리</span>
                            </button>
                            <button onclick="handleLogout()" class="hidden md:flex ml-2 px-3.5 py-2.5 rounded-xl bg-white/10 hover:bg-white/15 text-xs font-semibold items-center gap-1.5 transition cursor-pointer">
                                <i data-lucide="log-out" class="w-4 h-4"></i> 로그아웃
                            </button>
                        </div>
                    </div>
                </header>

                <!-- Main Admin Content -->
                <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8 flex-grow">
                    ${state.adminTab === 'calendar' ? renderAdminCalendarTab(staffList, todayHallStaff, todayKitchenStaff) : ''}
                    ${state.adminTab === 'attendance' ? renderAdminStaffAttendanceTab(staffList) : ''}
                    ${state.adminTab === 'approvals' ? renderAdminApprovalsTab(staffList) : ''}
                    ${state.adminTab === 'staff' ? renderAdminStaffTab(staffList) : ''}
                </main>
            `;
        }

        // 관리자 탭 1: 월간 근무 캘린더 (홀근무 / 주방근무 인원 및 이름 한눈에 표기)
        function renderAdminCalendarTab(staffList, todayHallStaff, todayKitchenStaff) {
            const year = state.calendarYear;
            const month = state.calendarMonth;
            const firstDay = new Date(year, month - 1, 1).getDay();
            const daysInMonth = new Date(year, month, 0).getDate();

            let calendarCells = '';
            for (let i = 0; i < firstDay; i++) {
                calendarCells += `<div class="min-h-[120px] bg-cream-100/60 rounded-2xl border border-cream-200/60"></div>`;
            }

            for (let d = 1; d <= daysInMonth; d++) {
                const dateStr = `${year}-${String(month).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
                const daySched = state.schedules[dateStr] || {};
                const hallWorkers = staffList.filter(s => s.department === '홀근무' && daySched[s.id]?.status === '근무');
                const kitchenWorkers = staffList.filter(s => s.department === '주방근무' && daySched[s.id]?.status === '근무');
                const isToday = dateStr === TODAY_STR;
                const dayOfWeek = (firstDay + d - 1) % 7;

                calendarCells += `
                    <div onclick="openDayScheduleModal('${dateStr}')"
                        class="min-h-[128px] p-2.5 rounded-2xl border transition cursor-pointer flex flex-col justify-between group hover:shadow-md hover:border-champagne-500
                        ${isToday ? 'bg-champagne-50 border-champagne-500 ring-2 ring-champagne-500/20' : 'bg-white border-cream-200'}">
                        <div class="flex items-center justify-between mb-1.5">
                            <span class="text-xs sm:text-sm font-bold ${isToday ? 'bg-obsidian-900 text-champagne-400 px-2 py-0.5 rounded-lg' : dayOfWeek === 0 ? 'text-rose-600' : dayOfWeek === 6 ? 'text-sky-700' : 'text-obsidian-900'}">
                                ${d}일 ${isToday ? '· 오늘' : ''}
                            </span>
                            <span class="text-[10px] font-bold text-stone-500 bg-cream-100 px-1.5 py-0.5 rounded">
                                총 ${hallWorkers.length + kitchenWorkers.length}명
                            </span>
                        </div>

                        <div class="space-y-1.5 text-xs">
                            <!-- 홀근무 인원 및 이름 -->
                            <div class="p-1.5 rounded-xl bg-amber-50/90 border border-amber-200/70">
                                <div class="flex items-center justify-between text-amber-950 font-bold mb-0.5">
                                    <span class="text-[11px]">홀근무</span>
                                    <span class="px-1.5 rounded bg-amber-200/80 text-amber-950 text-[10px]">${hallWorkers.length}명</span>
                                </div>
                                <p class="text-[11px] text-amber-900 leading-tight truncate" title="${hallWorkers.map(w => w.name).join(', ')}">
                                    ${hallWorkers.length > 0 ? hallWorkers.map(w => w.name).join(', ') : '-'}
                                </p>
                            </div>

                            <!-- 주방근무 인원 및 이름 -->
                            <div class="p-1.5 rounded-xl bg-emerald-50/90 border border-emerald-200/70">
                                <div class="flex items-center justify-between text-emerald-950 font-bold mb-0.5">
                                    <span class="text-[11px]">주방근무</span>
                                    <span class="px-1.5 rounded bg-emerald-200/80 text-emerald-950 text-[10px]">${kitchenWorkers.length}명</span>
                                </div>
                                <p class="text-[11px] text-emerald-900 leading-tight truncate" title="${kitchenWorkers.map(w => w.name).join(', ')}">
                                    ${kitchenWorkers.length > 0 ? kitchenWorkers.map(w => w.name).join(', ') : '-'}
                                </p>
                            </div>
                        </div>
                    </div>
                `;
            }

            return `
                <div class="space-y-6 animate-enter">
                    <!-- KPI 요약 카드 -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                        <div class="luxury-card rounded-2xl p-5 flex items-center justify-between">
                            <div>
                                <p class="text-xs font-bold text-stone-400 uppercase tracking-wider">TOTAL STAFF</p>
                                <p class="text-2xl font-serif font-bold text-obsidian-900 mt-1">${staffList.length}명</p>
                                <p class="text-xs text-stone-500 mt-1">홀 ${staffList.filter(s=>s.department==='홀근무').length}명 · 주방 ${staffList.filter(s=>s.department==='주방근무').length}명</p>
                            </div>
                            <div class="w-12 h-12 rounded-2xl obsidian-surface text-champagne-400 flex items-center justify-center border border-champagne-500/30">
                                <i data-lucide="users" class="w-5 h-5"></i>
                            </div>
                        </div>

                        <div class="luxury-card rounded-2xl p-5 flex items-center justify-between">
                            <div>
                                <p class="text-xs font-bold text-amber-800 uppercase tracking-wider">TODAY HALL</p>
                                <p class="text-2xl font-serif font-bold text-obsidian-900 mt-1">${todayHallStaff.length}명</p>
                                <p class="text-xs text-amber-900 font-medium mt-1 truncate max-w-[190px]">
                                    ${todayHallStaff.map(s => s.name).join(', ') || '배정 없음'}
                                </p>
                            </div>
                            <div class="w-12 h-12 rounded-2xl bg-amber-100/80 text-amber-800 flex items-center justify-center">
                                <i data-lucide="concierge-bell" class="w-5 h-5"></i>
                            </div>
                        </div>

                        <div class="luxury-card rounded-2xl p-5 flex items-center justify-between">
                            <div>
                                <p class="text-xs font-bold text-emerald-800 uppercase tracking-wider">TODAY KITCHEN</p>
                                <p class="text-2xl font-serif font-bold text-obsidian-900 mt-1">${todayKitchenStaff.length}명</p>
                                <p class="text-xs text-emerald-900 font-medium mt-1 truncate max-w-[190px]">
                                    ${todayKitchenStaff.map(s => s.name).join(', ') || '배정 없음'}
                                </p>
                            </div>
                            <div class="w-12 h-12 rounded-2xl bg-emerald-100/80 text-emerald-800 flex items-center justify-center">
                                <i data-lucide="chef-hat" class="w-5 h-5"></i>
                            </div>
                        </div>
                    </div>

                    <!-- 월간 캘린더 본문 -->
                    <div class="luxury-card rounded-3xl p-5 sm:p-8">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
                            <div class="flex items-center gap-3">
                                <button onclick="changeCalendarMonth(-1)" class="p-2.5 rounded-xl border border-cream-300 hover:bg-cream-100 text-obsidian-900 transition cursor-pointer">
                                    <i data-lucide="chevron-left" class="w-5 h-5"></i>
                                </button>
                                <h2 class="font-serif text-xl sm:text-2xl font-bold text-obsidian-900 min-w-[150px] text-center">
                                    ${year}년 ${month}월
                                </h2>
                                <button onclick="changeCalendarMonth(1)" class="p-2.5 rounded-xl border border-cream-300 hover:bg-cream-100 text-obsidian-900 transition cursor-pointer">
                                    <i data-lucide="chevron-right" class="w-5 h-5"></i>
                                </button>
                            </div>

                            <div class="flex flex-wrap items-center gap-2.5 text-xs">
                                <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-amber-50 text-amber-950 border border-amber-200 font-semibold">
                                    <span class="w-2 h-2 rounded-full bg-amber-500"></span> 홀근무
                                </span>
                                <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-emerald-50 text-emerald-950 border border-emerald-200 font-semibold">
                                    <span class="w-2 h-2 rounded-full bg-emerald-600"></span> 주방근무
                                </span>
                                <span class="text-stone-500 font-medium ml-1">* 일자 클릭 시 근무/휴무 배정</span>
                            </div>
                        </div>

                        <div class="overflow-x-auto pb-2">
                            <div class="min-w-[800px]">
                                <div class="grid grid-cols-7 gap-2 mb-2.5 text-center text-xs font-bold py-2.5 obsidian-surface text-white rounded-xl tracking-wider">
                                    <div class="text-rose-300">SUN</div>
                                    <div>MON</div>
                                    <div>TUE</div>
                                    <div>WED</div>
                                    <div>THU</div>
                                    <div>FRI</div>
                                    <div class="text-sky-300">SAT</div>
                                </div>
                                <div class="grid grid-cols-7 gap-2">
                                    ${calendarCells}
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            `;
        }

        // 관리자 탭 2: 직원별 월 근태 현황 (직원 화면과 동일한 테이블 + 직원별 엑셀 다운로드)
        function renderAdminStaffAttendanceTab(staffList) {
            if (!staffList || staffList.length === 0) {
                return `
                    <div class="luxury-card rounded-3xl p-8 text-center text-stone-500 text-sm animate-enter">
                        등록된 직원이 없습니다. [직원 및 계정 관리] 탭에서 직원을 먼저 등록해주세요.
                    </div>
                `;
            }

            let selectedStaff = staffList.find(s => s.id === state.selectedStaffForView);
            if (!selectedStaff) {
                selectedStaff = staffList[0];
                state.selectedStaffForView = selectedStaff.id;
            }

            const y = state.adminAttYear;
            const m = state.adminAttMonth;
            const daysInMonth = new Date(y, m, 0).getDate();
            const dayNames = ['일', '월', '화', '수', '목', '금', '토'];

            let workDaysCount = 0;
            let offDaysCount = 0;
            let recordedDaysCount = 0;
            let rowsHtml = '';

            for (let d = 1; d <= daysInMonth; d++) {
                const dateObj = new Date(y, m - 1, d);
                const dayLabel = dayNames[dateObj.getDay()];
                const dateStr = `${y}-${String(m).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
                const rec = state.schedules[dateStr]?.[selectedStaff.id] || {
                    status: '근무',
                    clockIn: '',
                    clockOut: '',
                    note: ''
                };
                const isToday = dateStr === TODAY_STR;
                const isWork = rec.status === '근무';

                if (isWork) {
                    workDaysCount++;
                    if (rec.clockIn || rec.clockOut) recordedDaysCount++;
                } else {
                    offDaysCount++;
                }

                rowsHtml += `
                    <tr class="${isToday ? 'bg-champagne-50 font-semibold' : 'hover:bg-cream-50/80'} transition">
                        <td class="py-3.5 px-4 text-obsidian-900 whitespace-nowrap">
                            ${y}.${String(m).padStart(2, '0')}.${String(d).padStart(2, '0')}
                            <span class="text-xs ml-1 ${dayLabel === '일' ? 'text-rose-500' : dayLabel === '토' ? 'text-sky-600' : 'text-stone-400'}">(${dayLabel})</span>
                            ${isToday ? '<span class="ml-1.5 text-[10px] px-1.5 py-0.5 rounded bg-obsidian-900 text-champagne-400 font-bold">오늘</span>' : ''}
                        </td>
                        <td class="py-3.5 px-4">
                            <span class="px-2.5 py-1 rounded-full text-xs font-bold ${isWork ? 'bg-amber-100 text-amber-950' : 'bg-rose-100 text-rose-800'}">
                                ${rec.status}
                            </span>
                        </td>
                        <td class="py-3.5 px-4 font-mono text-xs ${rec.clockIn ? 'text-obsidian-900 font-bold' : 'text-stone-400'}">
                            ${isWork ? (rec.clockIn || '-') : '-'}
                        </td>
                        <td class="py-3.5 px-4 font-mono text-xs ${rec.clockOut ? 'text-obsidian-900 font-bold' : 'text-stone-400'}">
                            ${isWork ? (rec.clockOut || '-') : '-'}
                        </td>
                        <td class="py-3.5 px-4 text-xs">
                            ${rec.note ? `
                                <span class="px-2.5 py-1 rounded-lg font-bold ${rec.note.includes('수정') ? 'bg-sky-100 text-sky-900' : 'bg-cream-200 text-obsidian-800'}">
                                    ${rec.note}
                                </span>
                            ` : '<span class="text-stone-300">-</span>'}
                        </td>
                    </tr>
                `;
            }

            return `
                <div class="space-y-6 animate-enter">
                    <!-- 상단 직원 선택 바 및 엑셀 다운로드 버튼 -->
                    <div class="luxury-card rounded-3xl p-6 sm:p-7">
                        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 border-b border-cream-200 pb-5 mb-5">
                            <div>
                                <span class="font-display text-xs font-bold text-champagne-600 uppercase tracking-widest">STAFF MONTHLY ATTENDANCE</span>
                                <h2 class="font-serif text-xl sm:text-2xl font-bold text-obsidian-900 mt-0.5">직원별 월간 근태 현황 및 엑셀 출력</h2>
                                <p class="text-xs text-stone-500 mt-1">직원 화면과 동일한 일자별 근무·출퇴근·비고 기록을 확인하고 직원별 엑셀 파일로 다운로드할 수 있습니다.</p>
                            </div>

                            <div class="flex flex-wrap items-center gap-2.5">
                                <!-- 연월 이동 -->
                                <div class="flex items-center gap-1.5 bg-cream-100 p-1.5 rounded-xl border border-cream-200">
                                    <button onclick="changeAdminAttMonth(-1)" class="p-1.5 rounded-lg hover:bg-white text-obsidian-900 transition cursor-pointer">
                                        <i data-lucide="chevron-left" class="w-4 h-4"></i>
                                    </button>
                                    <span class="font-serif font-bold text-sm text-obsidian-900 px-2 min-w-[92px] text-center">${y}년 ${m}월</span>
                                    <button onclick="changeAdminAttMonth(1)" class="p-1.5 rounded-lg hover:bg-white text-obsidian-900 transition cursor-pointer">
                                        <i data-lucide="chevron-right" class="w-4 h-4"></i>
                                    </button>
                                </div>

                                <!-- 선택 직원 엑셀 다운로드 버튼 -->
                                <button onclick="downloadStaffMonthlyExcel('${selectedStaff.id}')"
                                    class="px-4 py-2.5 rounded-xl bg-emerald-800 hover:bg-emerald-900 text-white text-xs sm:text-sm font-bold shadow-md transition flex items-center gap-2 cursor-pointer">
                                    <i data-lucide="download" class="w-4 h-4 text-emerald-200"></i>
                                    <span>${selectedStaff.name} 엑셀 다운로드 (.csv)</span>
                                </button>
                            </div>
                        </div>

                        <!-- 직원 선택 필 버튼 목록 -->
                        <div class="flex flex-wrap items-center gap-2 mb-5">
                            ${staffList.map(staff => {
                                const active = staff.id === selectedStaff.id;
                                return `
                                    <button onclick="setSelectedStaffForView('${staff.id}')"
                                        class="px-4 py-2 rounded-xl text-xs font-bold transition flex items-center gap-2 border cursor-pointer
                                        ${active ? 'obsidian-surface text-champagne-400 border-obsidian-900 shadow-sm' : 'bg-cream-50 text-stone-700 border-cream-200 hover:bg-cream-100'}">
                                        <span>${staff.name}</span>
                                        <span class="text-[10px] px-1.5 py-0.5 rounded-full ${active ? 'bg-white/15 text-white' : staff.department === '홀근무' ? 'bg-amber-100 text-amber-900' : 'bg-emerald-100 text-emerald-900'}">
                                            ${staff.department}
                                        </span>
                                    </button>
                                `;
                            }).join('')}
                        </div>

                        <!-- 선택 직원 요약 바 -->
                        <div class="grid grid-cols-3 gap-3 mb-5">
                            <div class="p-3.5 rounded-2xl bg-cream-50 border border-cream-200">
                                <span class="text-[11px] font-bold text-stone-400 block">대상 직원</span>
                                <strong class="text-sm sm:text-base text-obsidian-900">${selectedStaff.name} (${selectedStaff.department})</strong>
                            </div>
                            <div class="p-3.5 rounded-2xl bg-amber-50/70 border border-amber-200/70">
                                <span class="text-[11px] font-bold text-amber-800 block">근무 배정 / 실제 출근</span>
                                <strong class="text-sm sm:text-base text-amber-950">${workDaysCount}일 / ${recordedDaysCount}일 기록</strong>
                            </div>
                            <div class="p-3.5 rounded-2xl bg-rose-50/70 border border-rose-200/70">
                                <span class="text-[11px] font-bold text-rose-700 block">지정 휴무일</span>
                                <strong class="text-sm sm:text-base text-rose-900">${offDaysCount}일</strong>
                            </div>
                        </div>

                        <!-- 직원 화면과 동일한 일자별 근태 테이블 -->
                        <div class="overflow-x-auto max-h-[540px] overflow-y-auto rounded-2xl border border-cream-200">
                            <table class="w-full text-left border-collapse text-sm">
                                <thead class="obsidian-surface text-white text-xs uppercase sticky top-0">
                                    <tr>
                                        <th class="py-3.5 px-4">일자</th>
                                        <th class="py-3.5 px-4">구분</th>
                                        <th class="py-3.5 px-4">출근 시간</th>
                                        <th class="py-3.5 px-4">퇴근 시간</th>
                                        <th class="py-3.5 px-4">비고</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-cream-100 bg-white">
                                    ${rowsHtml}
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            `;
        }

        // 관리자 탭 3: 근태 수정 및 승인함
        function renderAdminApprovalsTab(staffList) {
            const pendingAtt = state.attendanceRequests.filter(r => r.status === 'pending');
            const doneAtt = state.attendanceRequests.filter(r => r.status !== 'pending');
            const pendingLeaves = state.leaveRequests.filter(r => r.status === 'pending');
            const doneLeaves = state.leaveRequests.filter(r => r.status !== 'pending');
            const lockedUsers = staffList.filter(u => u.locked || u.resetRequested);

            return `
                <div class="space-y-8 animate-enter">
                    <!-- Section 0: 비밀번호 초기화 요청함 -->
                    <div class="luxury-card rounded-3xl p-6 sm:p-7">
                        <div class="flex items-center justify-between border-b border-cream-200 pb-4 mb-5">
                            <div>
                                <span class="font-display text-xs font-bold text-champagne-600 uppercase tracking-widest">SECURITY RESET</span>
                                <h2 class="font-serif text-xl font-bold text-obsidian-900">비밀번호 5회 오류 잠금 및 초기화 요청</h2>
                            </div>
                            <span class="px-3 py-1 rounded-full ${lockedUsers.length > 0 ? 'bg-rose-100 text-rose-800' : 'bg-cream-100 text-stone-500'} text-xs font-bold">
                                요청 ${lockedUsers.length}건
                            </span>
                        </div>

                        ${lockedUsers.length === 0 ? `
                            <div class="text-center py-6 bg-cream-50 rounded-2xl border border-dashed border-cream-300 text-stone-400 text-sm">
                                현재 잠금 해제 및 비밀번호 초기화를 요청한 직원이 없습니다.
                            </div>
                        ` : `
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                ${lockedUsers.map(u => `
                                    <div class="p-4 rounded-2xl border border-rose-200 bg-rose-50/50 flex items-center justify-between gap-4">
                                        <div>
                                            <div class="flex items-center gap-2">
                                                <span class="font-bold text-obsidian-900">${u.name}</span>
                                                <span class="text-xs px-2 py-0.5 rounded-full bg-white border border-stone-200 text-stone-700">${u.department}</span>
                                                <span class="text-xs font-bold text-rose-600">잠금상태</span>
                                            </div>
                                            <p class="text-xs text-stone-600 mt-1">비밀번호 5회 이상 오류로 접속이 제한되었습니다.</p>
                                        </div>
                                        <button onclick="quickResetTo123456('${u.id}')"
                                            class="px-4 py-2.5 rounded-xl bg-obsidian-900 text-champagne-400 text-xs font-bold hover:bg-obsidian-800 transition shrink-0 cursor-pointer">
                                            초기화 (123456)
                                        </button>
                                    </div>
                                `).join('')}
                            </div>
                        `}
                    </div>

                    <!-- Section A: 출퇴근 누락 수정 요청 -->
                    <div class="luxury-card rounded-3xl p-6 sm:p-7">
                        <div class="flex items-center justify-between border-b border-cream-200 pb-4 mb-5">
                            <div>
                                <span class="font-display text-xs font-bold text-champagne-600 uppercase tracking-widest">ATTENDANCE CORRECTION</span>
                                <h2 class="font-serif text-xl font-bold text-obsidian-900">출근/퇴근 누락 수정 요청 관리</h2>
                                <p class="text-xs text-stone-500 mt-1">승인 시 실제 출·퇴근 시간이 반영되며 비고란에 <strong>'출근확인 미등록 수정'</strong>이 자동 기재됩니다.</p>
                            </div>
                            <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-bold">대기 ${pendingAtt.length}건</span>
                        </div>

                        ${pendingAtt.length === 0 ? `
                            <div class="text-center py-8 bg-cream-50 rounded-2xl border border-dashed border-cream-300 text-stone-400 text-sm">
                                현재 대기 중인 출퇴근 누락 수정 요청이 없습니다.
                            </div>
                        ` : `
                            <div class="space-y-4">
                                ${pendingAtt.map(req => `
                                    <div class="p-4 sm:p-5 rounded-2xl border border-champagne-500/40 bg-champagne-50/40 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                                        <div class="space-y-1.5">
                                            <div class="flex items-center gap-2">
                                                <span class="font-bold text-obsidian-900 text-base">${req.userName}</span>
                                                <span class="text-xs px-2 py-0.5 rounded-full ${req.department === '홀근무' ? 'bg-amber-100 text-amber-900' : 'bg-emerald-100 text-emerald-900'} font-semibold">${req.department}</span>
                                                <span class="text-xs font-bold text-obsidian-800 bg-white px-2.5 py-0.5 rounded-lg border border-cream-300">대상일: ${req.date}</span>
                                            </div>
                                            <p class="text-sm text-stone-700">요청 사유: "${req.reason}"</p>
                                            <p class="text-xs text-stone-400">접수일시: ${req.createdAt}</p>
                                        </div>

                                        <div class="flex flex-wrap items-end gap-2.5 bg-white p-3.5 rounded-xl border border-cream-200">
                                            <div>
                                                <label class="block text-[11px] font-bold text-stone-500 mb-1">출근 시간</label>
                                                <input type="time" id="req-in-${req.id}" value="${req.clockIn}" class="px-2.5 py-1.5 rounded-lg border border-stone-300 text-xs font-mono">
                                            </div>
                                            <div>
                                                <label class="block text-[11px] font-bold text-stone-500 mb-1">퇴근 시간</label>
                                                <input type="time" id="req-out-${req.id}" value="${req.clockOut}" class="px-2.5 py-1.5 rounded-lg border border-stone-300 text-xs font-mono">
                                            </div>
                                            <div class="flex-grow sm:flex-grow-0">
                                                <label class="block text-[11px] font-bold text-stone-500 mb-1">비고란 내용</label>
                                                <input type="text" id="req-note-${req.id}" value="출근확인 미등록 수정" class="w-44 px-2.5 py-1.5 rounded-lg border border-stone-300 text-xs font-semibold text-obsidian-900">
                                            </div>
                                            <button onclick="approveAttendanceRequest('${req.id}')"
                                                class="px-4 py-2 rounded-xl bg-obsidian-900 text-champagne-400 text-xs font-bold hover:bg-obsidian-800 transition cursor-pointer">
                                                승인 및 비고 반영
                                            </button>
                                        </div>
                                    </div>
                                `).join('')}
                            </div>
                        `}

                        <!-- 관리자 직접 근태 수동 수정 폼 -->
                        <div class="mt-6 pt-6 border-t border-cream-200">
                            <h3 class="text-sm font-bold text-obsidian-900 mb-3 flex items-center gap-1.5">
                                <i data-lucide="edit-3" class="w-4 h-4 text-champagne-600"></i>
                                관리자 직접 출·퇴근 시간 및 비고 수정
                            </h3>
                            <form onsubmit="handleManualAttendanceUpdate(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3 bg-cream-100/80 p-4 rounded-2xl border border-cream-200">
                                <div>
                                    <label class="block text-[11px] font-bold text-stone-500 mb-1">직원 선택</label>
                                    <select id="manual-user" class="w-full px-3 py-2 rounded-xl border border-stone-300 text-xs bg-white">
                                        ${staffList.map(s => `<option value="${s.id}">${s.name} (${s.department})</option>`).join('')}
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-[11px] font-bold text-stone-500 mb-1">근무 일자</label>
                                    <input type="date" id="manual-date" value="2026-12-04" class="w-full px-3 py-2 rounded-xl border border-stone-300 text-xs bg-white">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-bold text-stone-500 mb-1">출근 시간</label>
                                    <input type="time" id="manual-in" value="10:30" class="w-full px-3 py-2 rounded-xl border border-stone-300 text-xs bg-white">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-bold text-stone-500 mb-1">퇴근 시간</label>
                                    <input type="time" id="manual-out" value="22:00" class="w-full px-3 py-2 rounded-xl border border-stone-300 text-xs bg-white">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-bold text-stone-500 mb-1">비고란 내용</label>
                                    <input type="text" id="manual-note" value="출근확인 미등록 수정" class="w-full px-3 py-2 rounded-xl border border-stone-300 text-xs bg-white">
                                </div>
                                <div class="flex items-end">
                                    <button type="submit" class="w-full py-2 px-4 rounded-xl champagne-surface text-obsidian-950 font-bold text-xs hover:opacity-95 transition cursor-pointer">
                                        즉시 수정 반영
                                    </button>
                                </div>
                            </form>
                        </div>

                        ${doneAtt.length > 0 ? `
                            <div class="mt-5">
                                <p class="text-xs font-bold text-stone-400 mb-2">최근 처리 완료 내역</p>
                                <div class="space-y-1.5">
                                    ${doneAtt.map(r => `
                                        <div class="flex items-center justify-between text-xs px-3.5 py-2 rounded-xl bg-cream-50 text-stone-600">
                                            <span><strong>${r.userName}</strong> (${r.date}) · ${r.clockIn} ~ ${r.clockOut}</span>
                                            <span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-900 font-bold">승인완료</span>
                                        </div>
                                    `).join('')}
                                </div>
                            </div>
                        ` : ''}
                    </div>

                    <!-- Section B: 다음달 휴무 신청 승인 -->
                    <div class="luxury-card rounded-3xl p-6 sm:p-7">
                        <div class="flex items-center justify-between border-b border-cream-200 pb-4 mb-5">
                            <div>
                                <span class="font-display text-xs font-bold text-champagne-600 uppercase tracking-widest">NEXT MONTH DAY-OFF REQUESTS</span>
                                <h2 class="font-serif text-xl font-bold text-obsidian-900">다음달(2027년 1월) 휴무 신청 승인</h2>
                                <p class="text-xs text-stone-500 mt-1">승인 시 다음달 월간 근무 캘린더에 해당 직원이 <strong>'휴무'</strong>로 자동 반영됩니다.</p>
                            </div>
                            <span class="px-3 py-1 rounded-full bg-sky-100 text-sky-900 text-xs font-bold">대기 ${pendingLeaves.length}건</span>
                        </div>

                        ${pendingLeaves.length === 0 ? `
                            <div class="text-center py-8 bg-cream-50 rounded-2xl border border-dashed border-cream-300 text-stone-400 text-sm">
                                대기 중인 다음달 휴무 신청서가 없습니다.
                            </div>
                        ` : `
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                ${pendingLeaves.map(req => `
                                    <div class="p-4 rounded-2xl border border-cream-200 bg-white shadow-sm flex flex-col justify-between gap-4">
                                        <div>
                                            <div class="flex items-center justify-between mb-2">
                                                <div class="flex items-center gap-2">
                                                    <span class="font-bold text-obsidian-900">${req.userName}</span>
                                                    <span class="text-xs px-2 py-0.5 rounded-full ${req.department === '홀근무' ? 'bg-amber-100 text-amber-900' : 'bg-emerald-100 text-emerald-900'} font-medium">${req.department}</span>
                                                </div>
                                                <span class="text-xs font-bold text-rose-700 bg-rose-50 px-2.5 py-1 rounded-lg border border-rose-200">
                                                    희망일: ${req.date}
                                                </span>
                                            </div>
                                            <p class="text-sm text-stone-600 bg-cream-50 p-3 rounded-xl">${req.reason}</p>
                                        </div>
                                        <div class="flex items-center justify-end gap-2">
                                            <button onclick="handleLeaveDecision('${req.id}', 'rejected')"
                                                class="px-4 py-2 rounded-xl border border-stone-300 text-stone-600 text-xs font-semibold hover:bg-stone-100 transition cursor-pointer">
                                                반려
                                            </button>
                                            <button onclick="handleLeaveDecision('${req.id}', 'approved')"
                                                class="px-4 py-2 rounded-xl bg-obsidian-900 text-champagne-400 text-xs font-bold hover:bg-obsidian-800 transition cursor-pointer">
                                                휴무 승인 (캘린더 반영)
                                            </button>
                                        </div>
                                    </div>
                                `).join('')}
                            </div>
                        `}

                        ${doneLeaves.length > 0 ? `
                            <div class="mt-5 pt-4 border-t border-cream-200">
                                <p class="text-xs font-bold text-stone-400 mb-2">처리 완료된 휴무 신청</p>
                                <div class="space-y-1.5">
                                    ${doneLeaves.map(r => `
                                        <div class="flex items-center justify-between text-xs px-3.5 py-2 rounded-xl bg-cream-50 text-stone-600">
                                            <span><strong>${r.userName}</strong> (${r.department}) · 신청일: <strong>${r.date}</strong></span>
                                            <span class="px-2 py-0.5 rounded font-bold ${r.status === 'approved' ? 'bg-emerald-100 text-emerald-900' : 'bg-rose-100 text-rose-800'}">
                                                ${r.status === 'approved' ? '승인됨' : '반려됨'}
                                            </span>
                                        </div>
                                    `).join('')}
                                </div>
                            </div>
                        ` : ''}
                    </div>
                </div>
            `;
        }

        // 관리자 탭 4: 직원 및 계정 관리
        function renderAdminStaffTab(staffList) {
            return `
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 animate-enter">
                    <!-- 신규 직원 등록 및 6자리 비밀번호 발급 -->
                    <div class="luxury-card rounded-3xl p-6 sm:p-7 h-fit">
                        <span class="font-display text-xs font-bold text-champagne-600 uppercase tracking-widest">NEW STAFF ACCOUNT</span>
                        <h2 class="font-serif text-xl font-bold text-obsidian-900 mt-0.5 mb-2">신규 직원 등록 및 비밀번호 발급</h2>
                        <p class="text-xs text-stone-500 mb-5 leading-relaxed">
                            근무할 직원의 이름과 파트(홀근무/주방근무), 초기 비밀번호 6자리를 생성하여 공유해주세요.
                        </p>

                        <form onsubmit="handleAddStaff(event)" class="space-y-4">
                            <div>
                                <label class="block text-xs font-bold text-obsidian-800 mb-1.5">직원 이름</label>
                                <input type="text" id="new-staff-name" placeholder="예: 정다은" required
                                    class="w-full px-4 py-3 rounded-xl border border-stone-300 text-sm focus:outline-none focus:border-champagne-500">
                            </div>

                            <div>
                                <label class="block text-xs font-bold text-obsidian-800 mb-1.5">근무 파트 선택</label>
                                <select id="new-staff-dept" class="w-full px-4 py-3 rounded-xl border border-stone-300 text-sm bg-white focus:outline-none focus:border-champagne-500">
                                    <option value="홀근무">홀근무</option>
                                    <option value="주방근무">주방근무</option>
                                </select>
                            </div>

                            <div>
                                <div class="flex items-center justify-between mb-1.5">
                                    <label class="text-xs font-bold text-obsidian-800">초기 비밀번호 (숫자 6자리)</label>
                                    <button type="button" onclick="generateRandom6Digit()" class="text-xs text-champagne-600 hover:underline font-bold cursor-pointer">
                                        자동 6자리 생성
                                    </button>
                                </div>
                                <input type="text" id="new-staff-pw" maxlength="6" inputmode="numeric" value="555555" required
                                    class="w-full px-4 py-3 rounded-xl border border-stone-300 font-mono text-base tracking-widest focus:outline-none focus:border-champagne-500">
                            </div>

                            <button type="submit" class="w-full py-3.5 rounded-xl obsidian-surface text-champagne-400 font-bold text-sm shadow-md hover:opacity-95 transition flex items-center justify-center gap-2 cursor-pointer">
                                <i data-lucide="user-plus" class="w-4 h-4"></i>
                                <span>직원 계정 생성 및 발급</span>
                            </button>
                        </form>
                    </div>

                    <!-- 등록 직원 목록 -->
                    <div class="lg:col-span-2 luxury-card rounded-3xl p-6 sm:p-7">
                        <div class="flex items-center justify-between border-b border-cream-200 pb-4 mb-5">
                            <div>
                                <span class="font-display text-xs font-bold text-champagne-600 uppercase tracking-widest">STAFF DIRECTORY</span>
                                <h2 class="font-serif text-xl font-bold text-obsidian-900">등록 직원 목록 및 계정 보안 관리</h2>
                            </div>
                            <span class="text-xs font-bold text-stone-500">총 ${staffList.length}명</span>
                        </div>

                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="border-b border-cream-200 text-xs font-bold text-stone-400 uppercase">
                                        <th class="py-3 px-3">이름</th>
                                        <th class="py-3 px-3">근무파트</th>
                                        <th class="py-3 px-3">비밀번호</th>
                                        <th class="py-3 px-3">계정 상태</th>
                                        <th class="py-3 px-3 text-right">관리</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-cream-100 text-sm">
                                    ${staffList.map(staff => `
                                        <tr class="hover:bg-cream-50 transition">
                                            <td class="py-3.5 px-3 font-bold text-obsidian-900">${staff.name}</td>
                                            <td class="py-3.5 px-3">
                                                <span class="text-xs px-2.5 py-1 rounded-full font-bold ${staff.department === '홀근무' ? 'bg-amber-100 text-amber-900' : 'bg-emerald-100 text-emerald-900'}">
                                                    ${staff.department}
                                                </span>
                                            </td>
                                            <td class="py-3.5 px-3 font-mono text-stone-600">${staff.password}</td>
                                            <td class="py-3.5 px-3">
                                                ${staff.locked ? `
                                                    <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-bold">
                                                        <i data-lucide="lock" class="w-3 h-3"></i>
                                                        잠김 ${staff.resetRequested ? '(초기화요청)' : ''}
                                                    </span>
                                                ` : `
                                                    <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-900 text-xs font-bold">
                                                        정상
                                                    </span>
                                                `}
                                            </td>
                                            <td class="py-3.5 px-3 text-right">
                                                <div class="inline-flex items-center gap-1.5">
                                                    <button onclick="openResetPasswordModal('${staff.id}')"
                                                        class="px-3 py-1.5 rounded-lg bg-obsidian-900 text-champagne-400 text-xs font-bold hover:bg-obsidian-800 transition cursor-pointer">
                                                        비밀번호 초기화
                                                    </button>
                                                    <button onclick="openDeleteStaffModal('${staff.id}')"
                                                        class="px-2.5 py-1.5 rounded-lg border border-rose-200 text-rose-600 hover:bg-rose-50 text-xs font-bold transition cursor-pointer">
                                                        삭제
                                                    </button>
                                                </div>
                                            </td>
                                        </tr>
                                    `).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            `;
        }

        // [화면 2] 직원 전용 근태 포털 (일반 직원 로그인 시 2번째 화면만 노출)
        function renderEmployeePortal() {
            const user = state.currentUser;
            const todayRec = state.schedules[TODAY_STR]?.[user.id] || {
                status: '근무',
                clockIn: '',
                clockOut: '',
                note: ''
            };

            return `
                <!-- Employee Header -->
                <header class="obsidian-surface text-white shadow-xl sticky top-0 z-30 border-b border-champagne-500/25">
                    <div class="max-w-5xl mx-auto px-4 sm:px-6 py-4 flex items-center justify-between">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-xl bg-champagne-500/15 border border-champagne-500/40 flex items-center justify-center text-champagne-400">
                                <span class="font-display font-bold text-sm tracking-wider">RS</span>
                            </div>
                            <div>
                                <div class="flex items-center gap-2">
                                    <h1 class="font-serif text-base sm:text-lg font-bold text-white">린두서울 직원 근태 시스템</h1>
                                </div>
                                <p class="text-xs text-stone-400">
                                    <strong class="text-champagne-300">${user.name}</strong>님 · <span class="text-stone-300">${user.department}</span>
                                </p>
                            </div>
                        </div>
                        <button onclick="handleLogout()" class="px-3.5 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-xs font-bold flex items-center gap-1.5 transition cursor-pointer">
                            <i data-lucide="log-out" class="w-4 h-4"></i> 로그아웃
                        </button>
                    </div>
                </header>

                <main class="max-w-5xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8 flex-grow space-y-6">
                    <!-- Section 1: 오늘의 출퇴근 체크 카드 -->
                    <div class="luxury-card-elevated rounded-3xl p-6 sm:p-8 border-t-4 border-t-champagne-500">
                        <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
                            <div>
                                <div class="flex items-center gap-2.5 mb-2">
                                    <span class="px-3 py-1 rounded-full text-xs font-bold ${todayRec.status === '근무' ? 'bg-obsidian-900 text-champagne-400' : 'bg-rose-100 text-rose-800'}">
                                        금일 ${todayRec.status}
                                    </span>
                                    <span class="text-xs font-semibold text-stone-500">2026년 12월 4일 (금요일)</span>
                                </div>
                                <h2 class="font-serif text-2xl sm:text-3xl font-bold text-obsidian-900">
                                    ${todayRec.status === '근무' ? '오늘의 출·퇴근 기록' : '금일은 지정 휴무일입니다'}
                                </h2>
                                <p class="text-xs text-stone-500 mt-1">
                                    ${todayRec.status === '근무' ? '출근 및 퇴근 시 아래 버튼을 눌러 실제 시각을 기록하세요.' : '편안한 휴식 되시길 바랍니다.'}
                                </p>

                                <div class="flex flex-wrap items-center gap-3.5 mt-4 text-sm">
                                    <div class="px-4 py-2.5 rounded-2xl bg-cream-100 border border-cream-200 min-w-[105px]">
                                        <span class="text-stone-500 text-[11px] font-bold block">출근 시간</span>
                                        <strong class="font-mono text-lg text-obsidian-900">${todayRec.clockIn || '미등록'}</strong>
                                    </div>
                                    <div class="px-4 py-2.5 rounded-2xl bg-cream-100 border border-cream-200 min-w-[105px]">
                                        <span class="text-stone-500 text-[11px] font-bold block">퇴근 시간</span>
                                        <strong class="font-mono text-lg text-obsidian-900">${todayRec.clockOut || '미등록'}</strong>
                                    </div>
                                    <div class="px-4 py-2.5 rounded-2xl bg-cream-100 border border-cream-200 min-w-[110px]">
                                        <span class="text-stone-500 text-[11px] font-bold block">비고</span>
                                        <strong class="text-sm text-champagne-600">${todayRec.note || '-'}</strong>
                                    </div>
                                </div>
                            </div>

                            <!-- 출근 / 퇴근 / 누락수정 버튼 -->
                            <div class="flex flex-col gap-2.5 min-w-[240px]">
                                <div class="grid grid-cols-2 gap-2.5">
                                    <button onclick="handleClockIn()"
                                        ${todayRec.status === '휴무' || todayRec.clockIn ? 'disabled' : ''}
                                        class="py-4 px-4 rounded-2xl font-bold text-sm shadow-md transition flex flex-col items-center justify-center gap-1.5 cursor-pointer
                                        ${todayRec.status === '휴무' || todayRec.clockIn ? 'bg-stone-200 text-stone-400 cursor-not-allowed' : 'obsidian-surface text-champagne-400 hover:opacity-95 active:scale-95'}">
                                        <i data-lucide="log-in" class="w-5 h-5"></i>
                                        <span>출근 체크</span>
                                    </button>
                                    <button onclick="handleClockOut()"
                                        ${todayRec.status === '휴무' || !todayRec.clockIn || todayRec.clockOut ? 'disabled' : ''}
                                        class="py-4 px-4 rounded-2xl font-bold text-sm shadow-md transition flex flex-col items-center justify-center gap-1.5 cursor-pointer
                                        ${todayRec.status === '휴무' || !todayRec.clockIn || todayRec.clockOut ? 'bg-stone-200 text-stone-400 cursor-not-allowed' : 'champagne-surface text-obsidian-950 hover:opacity-95 active:scale-95'}">
                                        <i data-lucide="log-out" class="w-5 h-5"></i>
                                        <span>퇴근 체크</span>
                                    </button>
                                </div>
                                <button onclick="openMissedAttendanceModal()"
                                    class="w-full py-2.5 px-4 rounded-xl border border-stone-300 bg-white hover:bg-cream-50 text-obsidian-800 text-xs font-bold transition flex items-center justify-center gap-1.5 cursor-pointer">
                                    <i data-lucide="alert-circle" class="w-4 h-4 text-champagne-600"></i>
                                    <span>출근 누락 / 시간 수정 요청</span>
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- 직원 서브 탭 네비게이션 -->
                    <div class="flex items-center gap-2 overflow-x-auto pb-1">
                        <button onclick="setEmployeeTab('status')"
                            class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap flex items-center gap-2 cursor-pointer ${state.employeeTab === 'status' ? 'bg-obsidian-900 text-champagne-400 shadow' : 'bg-white text-stone-600 hover:bg-cream-100 border border-cream-200'}">
                            <i data-lucide="calendar-check" class="w-4 h-4"></i>
                            <span>일자별 근무 현황</span>
                        </button>
                        <button onclick="setEmployeeTab('leave')"
                            class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap flex items-center gap-2 cursor-pointer ${state.employeeTab === 'leave' ? 'bg-obsidian-900 text-champagne-400 shadow' : 'bg-white text-stone-600 hover:bg-cream-100 border border-cream-200'}">
                            <i data-lucide="calendar-plus" class="w-4 h-4"></i>
                            <span>다음달 휴무 신청</span>
                        </button>
                        <button onclick="setEmployeeTab('password')"
                            class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap flex items-center gap-2 cursor-pointer ${state.employeeTab === 'password' ? 'bg-obsidian-900 text-champagne-400 shadow' : 'bg-white text-stone-600 hover:bg-cream-100 border border-cream-200'}">
                            <i data-lucide="key" class="w-4 h-4"></i>
                            <span>비밀번호 변경</span>
                        </button>
                    </div>

                    <!-- 탭 컨텐츠 -->
                    ${state.employeeTab === 'status' ? renderEmployeeStatusTab(user) : ''}
                    ${state.employeeTab === 'leave' ? renderEmployeeLeaveTab(user) : ''}
                    ${state.employeeTab === 'password' ? renderEmployeePasswordTab(user) : ''}
                </main>
            `;
        }

        // 직원 탭 1: 일자별 근무 현황
        function renderEmployeeStatusTab(user) {
            const y = state.empViewYear;
            const m = state.empViewMonth;
            const daysInMonth = new Date(y, m, 0).getDate();
            const dayNames = ['일', '월', '화', '수', '목', '금', '토'];

            let rowsHtml = '';
            for (let d = 1; d <= daysInMonth; d++) {
                const dateObj = new Date(y, m - 1, d);
                const dayLabel = dayNames[dateObj.getDay()];
                const dateStr = `${y}-${String(m).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
                const rec = state.schedules[dateStr]?.[user.id] || {
                    status: '근무',
                    clockIn: '',
                    clockOut: '',
                    note: ''
                };
                const isToday = dateStr === TODAY_STR;
                const isWork = rec.status === '근무';

                rowsHtml += `
                    <tr class="${isToday ? 'bg-champagne-50 font-semibold' : 'hover:bg-cream-50/80'} transition">
                        <td class="py-3.5 px-4 text-obsidian-900 whitespace-nowrap">
                            ${y}.${String(m).padStart(2, '0')}.${String(d).padStart(2, '0')}
                            <span class="text-xs ml-1 ${dayLabel === '일' ? 'text-rose-500' : dayLabel === '토' ? 'text-sky-600' : 'text-stone-400'}">(${dayLabel})</span>
                            ${isToday ? '<span class="ml-1.5 text-[10px] px-1.5 py-0.5 rounded bg-obsidian-900 text-champagne-400 font-bold">오늘</span>' : ''}
                        </td>
                        <td class="py-3.5 px-4">
                            <span class="px-2.5 py-1 rounded-full text-xs font-bold ${isWork ? 'bg-amber-100 text-amber-950' : 'bg-rose-100 text-rose-800'}">
                                ${rec.status}
                            </span>
                        </td>
                        <td class="py-3.5 px-4 font-mono text-xs ${rec.clockIn ? 'text-obsidian-900 font-bold' : 'text-stone-400'}">
                            ${isWork ? (rec.clockIn || '-') : '-'}
                        </td>
                        <td class="py-3.5 px-4 font-mono text-xs ${rec.clockOut ? 'text-obsidian-900 font-bold' : 'text-stone-400'}">
                            ${isWork ? (rec.clockOut || '-') : '-'}
                        </td>
                        <td class="py-3.5 px-4 text-xs">
                            ${rec.note ? `
                                <span class="px-2.5 py-1 rounded-lg font-bold ${rec.note.includes('수정') ? 'bg-sky-100 text-sky-900' : 'bg-cream-200 text-obsidian-800'}">
                                    ${rec.note}
                                </span>
                            ` : '<span class="text-stone-300">-</span>'}
                        </td>
                    </tr>
                `;
            }

            return `
                <div class="luxury-card rounded-3xl p-6 sm:p-7 animate-enter">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-cream-200 pb-4 mb-5">
                        <div class="flex items-center gap-3">
                            <button onclick="changeEmpViewMonth(-1)" class="p-2 rounded-xl border border-cream-300 hover:bg-cream-100 text-obsidian-900 cursor-pointer">
                                <i data-lucide="chevron-left" class="w-4 h-4"></i>
                            </button>
                            <div>
                                <h3 class="font-serif text-lg font-bold text-obsidian-900">${y}년 ${m}월 일자별 근무 현황</h3>
                                <p class="text-xs text-stone-500">일자별 근무/휴무 구분과 실제 출·퇴근 시각 및 비고란입니다.</p>
                            </div>
                            <button onclick="changeEmpViewMonth(1)" class="p-2 rounded-xl border border-cream-300 hover:bg-cream-100 text-obsidian-900 cursor-pointer">
                                <i data-lucide="chevron-right" class="w-4 h-4"></i>
                            </button>
                        </div>
                        <button onclick="openMissedAttendanceModal()" class="text-xs font-bold text-champagne-600 hover:underline self-start sm:self-auto cursor-pointer">
                            + 누락 시간 수정 요청하기
                        </button>
                    </div>

                    <div class="overflow-x-auto max-h-[520px] overflow-y-auto rounded-2xl border border-cream-200">
                        <table class="w-full text-left border-collapse text-sm">
                            <thead class="obsidian-surface text-white text-xs uppercase sticky top-0">
                                <tr>
                                    <th class="py-3.5 px-4">일자</th>
                                    <th class="py-3.5 px-4">구분</th>
                                    <th class="py-3.5 px-4">출근 시간</th>
                                    <th class="py-3.5 px-4">퇴근 시간</th>
                                    <th class="py-3.5 px-4">비고</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-cream-100 bg-white">
                                ${rowsHtml}
                            </tbody>
                        </table>
                    </div>
                </div>
            `;
        }

        // 직원 탭 2: 다음달(2027년 1월) 휴무 신청
        function renderEmployeeLeaveTab(user) {
            const myLeaves = state.leaveRequests.filter(r => r.userId === user.id);

            const firstDay = new Date(2027, 0, 1).getDay();
            let dayButtons = '';
            for (let i = 0; i < firstDay; i++) {
                dayButtons += `<div></div>`;
            }
            for (let d = 1; d <= 31; d++) {
                const ds = `2027-01-${String(d).padStart(2, '0')}`;
                const isSelected = selectedLeaveDate === ds;
                const existingReq = myLeaves.find(r => r.date === ds);

                dayButtons += `
                    <button type="button" onclick="selectNextMonthDay('${ds}')"
                        class="p-2.5 rounded-xl border text-xs font-bold transition flex flex-col items-center justify-center gap-0.5 cursor-pointer
                        ${isSelected ? 'bg-obsidian-900 text-champagne-400 border-obsidian-900 shadow' : 'bg-white hover:bg-champagne-50 border-cream-200 text-obsidian-900'}">
                        <span>${d}일</span>
                        ${existingReq ? `<span class="text-[9px] px-1 rounded ${existingReq.status === 'approved' ? 'bg-emerald-600 text-white' : existingReq.status === 'rejected' ? 'bg-rose-500 text-white' : 'bg-amber-400 text-obsidian-950'}">${existingReq.status === 'approved' ? '승인' : existingReq.status === 'rejected' ? '반려' : '대기'}</span>` : ''}
                    </button>
                `;
            }

            return `
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 animate-enter">
                    <!-- 휴무 신청 폼 -->
                    <div class="luxury-card rounded-3xl p-6 sm:p-7">
                        <span class="font-display text-xs font-bold text-champagne-600 uppercase tracking-widest">NEXT MONTH DAY-OFF</span>
                        <h3 class="font-serif text-lg font-bold text-obsidian-900 mt-0.5 mb-1">다음달(2027년 1월) 휴무 신청서</h3>
                        <p class="text-xs text-stone-500 mb-4">다음달 휴무는 전달에 미리 신청하며, 관리자(태훈, 재정) 승인 후 휴무가 확정됩니다.</p>

                        <div class="bg-cream-50 p-4 rounded-2xl border border-cream-200 mb-4">
                            <div class="text-center font-serif font-bold text-obsidian-900 text-sm mb-3">2027년 1월 희망 휴무일 선택</div>
                            <div class="grid grid-cols-7 gap-1.5 text-center text-[11px] font-bold text-stone-400 mb-1.5">
                                <div class="text-rose-500">일</div><div>월</div><div>화</div><div>수</div><div>목</div><div>금</div><div class="text-sky-600">토</div>
                            </div>
                            <div class="grid grid-cols-7 gap-1.5">
                                ${dayButtons}
                            </div>
                        </div>

                        <form onsubmit="submitLeaveRequest(event)" class="space-y-3">
                            <div class="flex items-center justify-between px-3.5 py-2.5 rounded-xl bg-champagne-50 border border-champagne-500/40 text-xs">
                                <span class="text-stone-600 font-medium">선택된 휴무 희망일:</span>
                                <strong class="text-obsidian-900 text-sm font-bold">${selectedLeaveDate}</strong>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-stone-700 mb-1">신청 사유 (선택)</label>
                                <input type="text" id="leave-reason" placeholder="예: 개인 일정으로 인한 정기 휴무 신청"
                                    class="w-full px-3.5 py-2.5 rounded-xl border border-stone-300 text-sm focus:outline-none focus:border-champagne-500">
                            </div>
                            <button type="submit" class="w-full py-3.5 rounded-xl obsidian-surface text-champagne-400 font-bold text-sm shadow-md hover:opacity-95 transition cursor-pointer">
                                관리자 승인 요청하기
                            </button>
                        </form>
                    </div>

                    <!-- 나의 휴무 신청 내역 -->
                    <div class="luxury-card rounded-3xl p-6 sm:p-7">
                        <h3 class="font-serif text-lg font-bold text-obsidian-900 mb-1">나의 다음달 휴무 신청 내역</h3>
                        <p class="text-xs text-stone-500 mb-5">관리자 승인 상태를 실시간으로 확인할 수 있습니다.</p>

                        ${myLeaves.length === 0 ? `
                            <div class="text-center py-12 bg-cream-50 rounded-2xl border border-dashed border-cream-300 text-stone-400 text-sm">
                                신청한 다음달 휴무 내역이 없습니다.
                            </div>
                        ` : `
                            <div class="space-y-3">
                                ${myLeaves.map(req => {
                                    const badge = {
                                        pending: '<span class="px-2.5 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-bold">대기중</span>',
                                        approved: '<span class="px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-900 text-xs font-bold">승인됨</span>',
                                        rejected: '<span class="px-2.5 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-bold">반려됨</span>'
                                    }[req.status];

                                    return `
                                        <div class="p-4 rounded-2xl border border-cream-200 bg-white flex items-center justify-between gap-3">
                                            <div>
                                                <div class="flex items-center gap-2">
                                                    <span class="font-bold text-obsidian-900">${req.date}</span>
                                                    ${badge}
                                                </div>
                                                <p class="text-xs text-stone-600 mt-1">${req.reason}</p>
                                                <p class="text-[11px] text-stone-400 mt-1">신청일: ${req.createdAt}</p>
                                            </div>
                                        </div>
                                    `;
                                }).join('')}
                            </div>
                        `}
                    </div>
                </div>
            `;
        }

        // 직원 탭 3: 비밀번호 변경
        function renderEmployeePasswordTab(user) {
            return `
                <div class="max-w-md mx-auto luxury-card rounded-3xl p-6 sm:p-8 animate-enter">
                    <div class="flex items-center gap-3 mb-5">
                        <div class="w-10 h-10 rounded-xl obsidian-surface text-champagne-400 flex items-center justify-center">
                            <i data-lucide="shield-check" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h3 class="font-serif text-lg font-bold text-obsidian-900">비밀번호 변경</h3>
                            <p class="text-xs text-stone-500">숫자 6자리 비밀번호로 변경할 수 있습니다.</p>
                        </div>
                    </div>

                    <form onsubmit="handleChangePassword(event)" class="space-y-4">
                        <div>
                            <label class="block text-xs font-bold text-stone-700 mb-1.5">현재 비밀번호 (6자리)</label>
                            <input type="password" id="cur-pw" maxlength="6" inputmode="numeric" required placeholder="••••••"
                                class="w-full px-4 py-3 rounded-xl border border-stone-300 font-mono text-base tracking-widest focus:outline-none focus:border-champagne-500">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-stone-700 mb-1.5">새 비밀번호 (숫자 6자리)</label>
                            <input type="password" id="new-pw" maxlength="6" inputmode="numeric" required placeholder="••••••"
                                class="w-full px-4 py-3 rounded-xl border border-stone-300 font-mono text-base tracking-widest focus:outline-none focus:border-champagne-500">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-stone-700 mb-1.5">새 비밀번호 확인</label>
                            <input type="password" id="confirm-pw" maxlength="6" inputmode="numeric" required placeholder="••••••"
                                class="w-full px-4 py-3 rounded-xl border border-stone-300 font-mono text-base tracking-widest focus:outline-none focus:border-champagne-500">
                        </div>
                        <button type="submit" class="w-full py-3.5 rounded-xl obsidian-surface text-champagne-400 font-bold text-sm shadow-md hover:opacity-95 transition cursor-pointer mt-2">
                            비밀번호 변경 저장
                        </button>
                    </form>
                </div>
            `;
        }

        // 메인 렌더링
        function render() {
            const app = document.getElementById('app');
            if (!state.currentUser) {
                app.innerHTML = renderLoginScreen();
            } else if (state.currentUser.role === 'admin') {
                app.innerHTML = renderAdminDashboard();
            } else {
                app.innerHTML = renderEmployeePortal();
            }
            lucide.createIcons();
        }

        window.addEventListener('DOMContentLoaded', () => {
            render();
        });
    </script>
</body>
</html>
