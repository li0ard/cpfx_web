<script lang="ts">
    import KeyRound from "@lucide/svelte/icons/key-round";
    import { Button } from "$lib/components/ui/button";
    import { Input } from "$lib/components/ui/input";
    import { Label } from "$lib/components/ui/label";
    import { proceed_pfx, encodePrivateKeyToPem } from "@li0ard/cpfx";

    let files = $state<FileList>(), password = $state("");

    const onReadFile = () => {
        if(!files) {
            alert("Пожалуйста, выберите файл");
            return;
        }
        const file = files[0];
        
        if(file.type !== "application/x-pkcs12") {
            alert("Пожалуйста, выберите .pfx/.p12 файл");
            return;
        }

        const reader = new FileReader();
        reader.onerror = () => alert('Ошибка при чтении файла');
        reader.onload = async (e: ProgressEvent<FileReader>) => {
            const pfxContent = new Uint8Array(e.target!.result as ArrayBuffer);
            try {
                const result = await proceed_pfx(pfxContent, password);
                const url = URL.createObjectURL(new Blob([encodePrivateKeyToPem(result)], { type: 'text/plain' }));
                const link = document.createElement('a');
                link.href = url;
                link.download = "exported.pem";
                link.click();
                URL.revokeObjectURL(url);
            } catch(e) {
                console.error(e);
                return alert("Произошла ошибка. Описание ошибки находится в консоли");
            }
        }
        reader.readAsArrayBuffer(file);
    }
</script>
<div class="mt-5 max-w-187.5 text-lg font-light text-foreground">
    <div class="w-full">
        <Label>PFX файл</Label>
        <Input bind:files type="file" class="mt-2" />
    </div>
    <div class="w-full mt-2">
        <Label>Пароль</Label>
        <Input bind:value={password} type="password" class="mt-2" />
    </div>
    <div class="w-full mt-2">
        <Button onclick={onReadFile} class="w-full"><KeyRound class="w-4 h-4 inline" />Извлечь</Button>
    </div>
</div>