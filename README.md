# Virtual-DrumKit-using-MATLAB
function virtual_drumkit

    % Config
    Fs = 44100;   % playback sample rate
    volume = 1.0; % master volume (0–1)

    % Load built-in or custom drum samples (replace with your own .wav if desired)
    % For simplicity, generate synthetic percussive sounds if wav not found
    drumSounds = struct();

    drumSounds.kick     = loadOrGen('kick.wav',     Fs, 80);   % Low thump
    drumSounds.snare    = loadOrGen('snare.wav',    Fs, 200);  % Snare hit
    drumSounds.hihat    = loadOrGen('hihat.wav',    Fs, 6000); % Hi-hat
    drumSounds.tom      = loadOrGen('tom.wav',      Fs, 120);  % Tom drum
    drumSounds.crash    = loadOrGen('crash.wav',    Fs, 400);  % Cymbal

    % Map keys to drum sounds
    key2drum = containers.Map( ...
        {'a','s','d','f','g'}, ...
        {'kick','snare','hihat','tom','crash'} );

    % UI Figure
    f = figure('Name','Virtual Drum Kit (MATLAB)','NumberTitle','off', ...
               'Color','w','MenuBar','none','ToolBar','none', ...
               'KeyPressFcn',@onKey,'CloseRequestFcn',@onClose, ...
               'Position', centerFig(1000,600));

    ax1 = subplot(1,2,1,'Parent',f); % waveform
    ax2 = subplot(1,2,2,'Parent',f); % spectrogram
    xlabel(ax1,'Time (s)'); ylabel(ax1,'Amplitude');
    title(ax1,'Waveform','FontWeight','bold');
    title(ax2,'Spectrogram','FontWeight','bold');

    uicontrol('Style','text','Parent',f,'Units','normalized', ...
        'Position',[0.05 0.01 0.9 0.05], ...
        'BackgroundColor','w','FontSize',11,'HorizontalAlignment','center', ...
        'String','Keys: A=Kick | S=Snare | D=HiHat | F=Tom | G=Crash | Esc=Quit');

    currentPlayer = [];

    % Key Handler
    function onKey(~,evt)
        k = evt.Key;
        if strcmp(k,'escape')
            onClose(); return;
        end
        if isKey(key2drum,k)
            drumName = key2drum(k);
            y = drumSounds.(drumName);
            y = y .* volume;

            %  Plot waveform
            t = (0:length(y)-1)/Fs;
            cla(ax1);
            plot(ax1,t,y,'k'); grid(ax1,'on');
            xlabel(ax1,'Time (s)'); ylabel(ax1,'Amplitude');
            title(ax1, sprintf('Waveform: %s', drumName));

            %  Plot spectrogram
            cla(ax2);
            spectrogram(y,256,128,256,Fs,'yaxis');
            title(ax2, sprintf('Spectrogram: %s', drumName));

            % Play sound
            if ~isempty(currentPlayer) && isvalid(currentPlayer)
                stop(currentPlayer);
            end
            currentPlayer = audioplayer(y,Fs);
            play(currentPlayer);
        end
    end

    function onClose(~,~)
        try
            if ~isempty(currentPlayer) && isvalid(currentPlayer), stop(currentPlayer); end
        catch, end
        delete(f);
    end

    
    function y = loadOrGen(fname,Fs,f0)
        % Try load wav, else synthesize percussive sound
        if exist(fname,'file')
            [y,Fs0] = audioread(fname);
            if size(y,2)>1, y = mean(y,2); end % mono
            if Fs0 ~= Fs, y = resample(y,Fs,Fs0); end
        else
            % Synthetic noise burst * exponential decay
            L = round(0.5*Fs);
            env = exp(-5*(0:L-1)/Fs);
            y = sin(2*pi*f0*(0:L-1)/Fs) .* env .* randn(1,L);
            y = y / max(abs(y));
        end
    end

    function p = centerFig(w,h)
        s = get(0,'ScreenSize');
        x = (s(3)-w)/2; y = (s(4)-h)/2;
        p = [x y w h];
    end
end
